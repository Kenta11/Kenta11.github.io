---
title: "MICRO-1 でロングジャンプをする"
date: 2026-12-07T19:35:00+09:00
tags: [MICRO-1]
---
**追記：BIX 命令使えば良かったのでは...？まあ，その場合は戻るアドレスをどこかに書いておかないといけないから，BIX とロングジャンプは一長一短か．**

久しぶりに MICRO-1 を触る機会があり，このマシンではジャンプできる範囲が狭いという点を思い出した．前に投稿した電卓プログラムはそれが原因で，最初に書いたバージョンではうまく動かなかった．そのため，うまくジャンプできるように，サブルーチンの並びを変えたり，命令数を削るなどの涙ぐましい努力をしたことを覚えている．

ジャンプできる範囲が狭い理由は機械命令の実装にあって，PC 相対で 8bit の即値を加算する仕組みだからである．つまり，メモリ空間は 16bit と広大であるが，ジャンプできる範囲は命令のアドレスから -128 から 127 の範囲である．ちょっと長いサブルーチンを書いてしまうと，そのサブルーチンをまたぐようなジャンプができなくなる．（現にそれで苦しんだ）

ただし，ジャンプできる範囲が狭いのは「機械命令の実装」が理由である．すなわち MICRO-1 そのものはジャンプできる範囲を制限しない．幸いにも EX 命令は好きに実装できる上に，よく考えたら命令長は 16 bit でなくてもいいのである．よって命令内に十分な大きさの即値を持たせて，メモリ空間のどこへでもジャンプできる機械命令を実装する余地があるのである．

# ロングジャンプ可能な32bit 命令を考える

今回考えるジャンプ命令は C 言語標準ライブラリにあるロングジャンプとは関係ないが，語感的に分かりやすいのでロングジャンプということにする．

まず EX 命令はアセンブラ的には何を実装しても許される．なので EX 命令は 32bit 長の命令とする．アセンブラは 32bit 命令をサポートしていないが，DC 疑似命令で好きな符号をハンドアセンブルできるから，この仕組みをハックする．

32bit 命令は以下の形式とする．

- 1 word 目
    - op は 0xF
    - ra, rb は今回使用しない
    - nd は即値で，PC にセットする上位 8 bit として扱う

|15...12|11...10| 9... 8| 7... 0|
|:-----:|:-----:|:-----:|:-----:|
|  op   |  ra   |   rb  |   nd  |

- 2 word 目
    - 基本的なエンコーディングは ~~考えるのが面倒なので~~ 既存の 16bit 命令と同じとする
        - BSR32: op = 0xE, ra = 2, rb = 2
        - RET32: op = 0xE, ra = 2, rb = 3
    - nd は即値で，PC にセットする下位 8 bit として扱う

|15...12|11...10| 9... 8| 7... 0|
|:-----:|:-----:|:-----:|:-----:|
|  op   |  ra   |   rb  |   nd  |

絶対アドレッシングの命令って初めて見たかもしれない．でも動けばいいんです．

# 実装する

マイクロプログラムには以下の変更を行った．32 bit 命令に関係する箇所のみ抜粋した．今回実装する BSR32, RET32 命令以外の 32bit 命令は無く，想定していないエンコーディングの命令を読んだ場合は HLT する．

```
*EX0:				;EX(OP=F)
	R4:=R4 AND:SWP 0FF      ;R4 <- R4[8:15], 0x00
*
	READ
	PC:=PC+1                ;INCREMENT PROGRAM COUNTER
*
	R5:=MM AND FF           ;R5 <- LOWER HALF OF INSTRUCTION (ND FIELD) 
	IR:=LBUS                ;IR <- INSTRUCTION
*
	R4:=R4+R5
*
	IOP	GOADD32       ;FUNCTIONAL BRANCH TO GOADD32...GOEX32
				;JUMP TABLE
*GOADD32:
	SET HLT        		;OP=0
*GOSUB32:
	SET HLT        		;OP=1
*GOAND32:
	SET HLT        		;OP=2
*GOOR32:
	SET HLT        		;OP=3
*GOXOR32:
	SET HLT        		;OP=4
*GOSHIFT32:
	SET HLT        		;OP=5
*GOMUNLT32:
	SET HLT        		;OP=6
*GODIV32:
	SET HLT        		;OP=7
*GOCMP32:
	SET HLT        		;OP=8
*GOMOVE32:
	SET HLT        		;OP=9
*GOLEA32:
	SET HLT        		;OP=A
*GOLX32:
	SET HLT        		;OP=B
*GOSTX32:
	SET HLT        		;OP=C
*GOSTACK32:
	SET HLT        		;OP=D
*GOBRANCH32:
	GOTO	BRANCH320	;OP=E
*GOEX32:
	SET HLT        		;OP=F
*BRANCH320:			;BP32,BZ32,BM32,BC32,BNP32,BNZ32,BNM32,BNC32,
                                ;B32,BI32,BSR32,RET32,RIO32,WIO32,NOP32,HLT32(OP=E)
	IAB	BP320             ;FUNCTIONAL BRANCH TO BP320-HLT320
*BP320:
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*BSR320:				;BSR(OP=E,RA=2,RB=2)
	R6:=R6+1		;INCREMENT ADDRESS-STACK POINTER
*
	WRITE
	SET BY R6-R7		;TEST STACK OVERFLOW
*
	IF ZER=1 THEN STOV
	SET BY PC               ;WRITE PC INTO ADDRESS STACK
*
	GOTO	FETCH
	PC:=R4			;PC<-D
*RET320:				;RET(OP=E,RA=2,RB=3)
	SET BY R6-3F		;TEST STACK UNDERFLOW
*
	IF ZER=1 THEN STUD
	READ
	R6:=R6-0		;DECREMENT ADDRESS-STACK POINTER
	WITH ONE
*
	GOTO	FETCH
	PC:=MM			;PC<-ADDRESS STACK
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
*
*
*
	SET HLT
*
```

動作確認用のプログラムは以下の通り．期待通りロングジャンプに成功すると，出力にメッセージが表示されるはずである．もちろん，ジャンプ先は通常のジャンプ命令では到達不能である．

```
TITLE SAMPLE
        ORG 0140
        EX 0, X"81(0)
        DC X"EA40
        LA 1, MSG0
        BSR PRINT
        HLT

MSG0:   DC ' L
        DC ' o
        DC ' n
        DC ' g
        DC '  
        DC ' j
        DC ' u
        DC ' m
        DC ' p
        DC '  
        DC ' c
        DC ' o
        DC ' m
        DC ' p
        DC ' l
        DC ' e
        DC ' t
        DC ' e
        DC ' !
        DC 0

PRINT0: WIO  LPT
        LEA  1, 1(1)
PRINT:  LX   0, (1)
        OR   0, (0)
        BNZ  PRINT0
        RET

        ORG 8140
        NOP
        EX 0, (0)
        DC X"EB00
END
```

# m1sim で実行する

実行結果は下の通り．ロングジャンプに成功し，しかもジャンプ元に戻ることができた．期待通りのメッセージが出力された．

```
Long jump complete!
```

# まとめ

MICRO-1 の機械命令でジャンプできなかったアドレスに対して，マイクロプログラムを変更することでロングジャンプ用の命令を実現し，実際にジャンプできることを明らかにした．

学生時代は EX 命令にせいぜい変わり種の 16bit 命令を実装する発想しかなかったが，今回のように可変長の命令を実装し，本来の機械命令と命令長では実現できなかった機能を設けられることが分かった．せっかくの CISC プロセッサなのだから，命令長なんて好きなだけ増やして遊んで良いのである．

