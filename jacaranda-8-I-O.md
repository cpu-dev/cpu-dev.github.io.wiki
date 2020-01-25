このページではjacaranda-8にI/Oの機能を追加していく。

## UARTモジュールをつくる
//TODO

## UART TXをしてみる
jacaranda-8のメモリ空間上にUART TXのコンフィグ用MMIO領域をつくります。
ここでは、255番地から253番地までをUART TXのコンフィグ用MMIO領域として確保します。

|address|description|note|
|-------|-----------|----|
|255|UART FLAG REGISTER 1||
|254|UART FLAG REGISTER 2|read only|
|253|UART TX DATA||

### UART FLAG REGISTER 1(UFR1)

|7-1|0|
|---|-|
|reserved|tx_en|

|flag name|description|
|---------|-----------|
|tx_en|tx enable flag. tx_enが1のときUART TXは有効です|

### UART FLAG REGISTER 2(UFR2)

|7-1|0|
|---|-|
|reserved|busy_flag|

|flag_name|description|
|---------|-----------|
|busy_flag|busy flag. txが送信中であるとき、busy_flagは1となります。busy_flagが1のときにUART TX DATAへ書き込むのは禁止されています。|

verilogを簡単に書くため、flagレジスタを2つ用意し一方はread onlyとしています。

### UFR1のデータパス
//todo

### UFR2のデータパス
//todo

### UART TX DATAのデータパス
//todo

### UART TXのためのサンプルプログラム

```
ldih 0
ldil 1
mov r0, r3
ldih f
ldil f
st r0, r3
ldih a
ldil a
mov r0, r3
ldih f
ldil d
mov r1, r3
ldih f
ldil e
ld r2, r3
ldih 0
ldil 1
and r2, r3
cmp r2, r3
ldih 0
ldil 5
je r3
st r0, r1
ldih 1
ldil b
jmp r3
```