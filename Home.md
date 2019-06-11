[系統架構](https://docs.google.com/drawings/d/1MwuEfFOUnH9UfhpaneUJGuJwlCmiadYIfIOa9XMekl0)  
![系統架構](https://docs.google.com/drawings/d/e/2PACX-1vSInbwl7T7BIf1N4Yl6j2kh32GTFu6J8tsGABI9jgopy4dIz1-b0l-FUPGvMY1n_jk0AWDDIhloMh7f/pub?w=2144&h=842)
[使用案例](https://docs.google.com/drawings/d/1g3FEoRXB-rqZv8PPFIOcaHU6tUU8R4So-qWsbWFibiY/edit)
![使用案例](https://docs.google.com/drawings/d/e/2PACX-1vTygo-4da8KTvtkjcp9tqNRoN52xHpn7ICBKC4JUuoQTLi0wuPN8jE1u73_ILh97VdcLd926rkdyx9J/pub?w=1033&h=713)

## crawler 爬蟲
> 專門放置爬蟲的程式以平台為單位

## analyzer 分析
> 函式回傳`資訊`放這裡

## generator 生成
> 函式回傳或生成(save)`檔案`放這裡

## helper
> 放置`共用`的程式  
 例: 靜態的網域如 `https://www.youtube.com` 可能會有 domains.py

## log
> 放置副檔名為`log`的日誌檔

## file
> 放置所有產生的檔案不論是爬蟲爬下來的`json`還是剪完影片輸出的`mp4`都放這  
 **注意**: 要把這些暫存檔案加入 [忽略檔案](.gitignore)

## test
> [就是測試 *等待提托編輯*] (這部分目前由`提托`本人主導)