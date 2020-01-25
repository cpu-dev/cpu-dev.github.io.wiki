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
|tx_en|tx enable flag.tx_enが1のときUART TXは有効です|































































