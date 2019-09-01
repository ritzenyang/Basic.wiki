ESP8266基本學習筆記
### 
ESP8266 ( 3 ~ 3.6 V )
### 硬體IO版本
可參考Node MCU Board來了解ESP8266所有IO腳位, 而最陽春的ESP-01則是只有GPIO0 GPIO2 RST CH_PD(接3.3v時開啟通訊模式). 其中GPIO0+GPIO2也可以合併用做I2C通道 GPIO0也可以當作接1-wire sensors(預設)的通道.

![NODE MCU BOARD](https://docs.google.com/drawings/d/se5DU8HFRNx8gC9IapULg5Q/image?parent=1EiYugfu12X2_pmfmu2O19CcLX0ALgLM4r2YxKYyJon8&rev=36&h=432&w=705&ac=1)
![ESP-01 BOARD](https://lh4.googleusercontent.com/_Ujj3UrwiT7YWr3OThPTYYs3dO05nw3d2Yfk_O3j0onGhe9EPfj0Krz_fOwtex3QihKbnbSpaP8x2pt9yiw3AncCXnuD5bkZNCUvIFAhp883JTkqfXeq2ZfCmFRAdv15sI8iS74)


### 工作型態
 AP ( Access Point, 無線網路基地台作為熱點，實現直接對連 )、STA ( Station, 通過路線器連線)  和 AP+STA( 混和模式 ) 三種模式
  
### AT Command
ESP8266 無線模組的指令主要分為：基礎 AT 指令、WiFi 功能 AT 指令、TCP/IP 工具箱 AT 指令 ... 等，根據韌體版本的不同，會新增或修改 AT 指令以方便使用者的操作。

每一條指令可以細分四種命令：
測試命令

1. AT+指令=?
> =? 用於查詢設置指令或內部設置的參數，以及其取值範圍；白話一點，就是測試剛剛下的 AT+指令 是否成功
查詢命令  

1. AT+指令?

> ? 返回該指令的當前設定值
設置命令  

1. AT+指令=...

> =... 用來設置用戶自定義的參數值
執行命令  

1. AT+指令

> 用來執行模組內部已定義的程序  

要注意下面幾點：
* 不是每條 AT 指令都具備上面 4 種命令
* 前後若加上雙引號代表字串
* 鮑率 ( Baud Rate ) 依韌體板本會有所不同，版本 0018000902 預設使用 9600 bps  
  * ESP-01 因為使用的韌體版本不同會有不同的 BaudRate。藍板 ( 001800902 )：9600 bps；黑板 AT v0.23, SDK v1.0.1：115200 bps。
  * ESP8266 開機時亂碼的原因：這是因為開機時會先跑 boot rom 的一段 log，然後才會進入到用戶程式區，而這兩個時段使用的 鮑率不一樣。boot rom 是 74880 bps，用戶程式區就是 AT Command 韌體所定義的 9600 bps。

直接操作 ESP8200, ESP-01  AP+STA ( 混和模式 ) 三種模式來間接說明無線模組的 AP ( Access Point, 無線網路基地台 )、STA ( Station, 個人工作站 ) 模式指令，方法步驟如下：
PC 與手機測試軟體下載與安裝

* 取得無線網路的 SSID ( Service Set Identifier， 無線網路的名稱或識別碼 ) 與密碼

* ESP8266, ESP-01 無線模組通訊接線

* ESP8266 無線模組 AT 指令操作 ( 以 AP+STA 模式說明 AP 和 STA 模式 )


## REF
* [操控 ESP8266 無線模組 - 經由 AP、STA 和 AP+STA 三種模式，學習 ESP8266 AT 指令](http://ruten-proteus.blogspot.com/2014/12/esp8266-at-command.html)
* [ESP8266 WiFi 模組用戶手冊 V1.0](http://www.icshopping.com.tw/368030500646/ESP8266%20ESP-01%20%E4%B8%B2%E5%8F%A3WIFI%20%E7%84%A1%E7%B7%9A%E6%A8%A1%E7%B5%84.pdf)
* [Language Reference](https://docs.google.com/document/d/1EiYugfu12X2_pmfmu2O19CcLX0ALgLM4r2YxKYyJon8/pub) For ESP Basic 3.0 aXX: 
* [ESP8266 IoT 大黑板 （AiCloud 2.0 新版本）](https://wiki.ai-thinker.com/esp8266/boards/black_t5_aicloudv2)