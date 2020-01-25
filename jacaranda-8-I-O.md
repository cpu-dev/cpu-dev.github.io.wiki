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
|busy_flag|busy flag. txが送信中であるとき、busy_flagは1となります。busy_flagが1のときにtx_dataへ書き込むのは禁止されています。|

verilogを簡単に書くため、flagレジスタを2つ用意し一方はread onlyとしています。
