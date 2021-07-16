ArcticDungeon是一個副本插件，但它並非以創建新世界的形式來啟動副本，而是在虛空世界複製地形<br />
以下章節將告訴你如何設定本插件來使用<br />
**你必須安裝FastAsyncWorldEdit作為前置插件**

# 計分板設定
裝了本插件後會啟動計分板功能，因此你不應該安裝任何計分板插件<br />
打開`lang.yml`，你應該能夠設置計分板標題及玩家數據顯示內容<br />
插件支援十六進制顏色代碼，請參考[IridiumColorAPI](https://github.com/Iridium-Development/IridiumColorAPI)<br />
很遺憾，由於我有點懶散，因此部分顯示訊息我hardcode在插件內，例如組隊訊息，你無法修改 >_.

# 設定場地
首先你需要到`/plugins/ArcticDungeon/landscapeContainer`資料夾內創建一個json檔案，範例如下:
```json
{
  "containerId": "Portal1OriginLand",
  "worldName": "Portal1OriginLand",
  "buildingReferenceFileName": "Portal1OriginLand",
  "landscapeList": [
    {
      "index": 0,
      "generated": false
    },
    {
      "index": 1,
      "generated": false
    }
  ]
}
``` 
*建議containerId, worldName, buildingReferenceFileName設置為同一名稱*

然後你需要準備一個`{buildingReferenceFileName}.schem`檔案，請注意插件會從高度256**向下**複製建築物，因此請確保你的.schem檔案在複製時的方位正確。<br />
將.schem放入`/plugins/ArcticDungeon/buildings`資料夾內

**未完待續**

# 入場門檻設定
還沒寫好 /_\

# config.json
正常情況下，你不需要修改這個檔案，創建好場地後更不要修改。