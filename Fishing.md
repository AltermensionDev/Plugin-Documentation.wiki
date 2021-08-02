
# 總攬
<br />不同區域可以釣到的魚不一樣
<br />有些魚需要比較高的釣魚等級才能釣到
<br />魚上鉤後會開始拉鋸戰 如圖:
<br />上面那條是魚的力氣 會隨時間增加
<br />玩家每次拉鉤（有冷卻）
<br />魚的力氣會減少 減少幅度由`MMOITEMS`的`FISHING_POWER`決定(底下會介紹

![](https://media.discordapp.net/attachments/860874523405975562/871683348349726770/unknown.png?width=1440&height=599)

魚的力氣歸零後 會有2種結果
1. 拉上來的是怪物
2. 拉上來的是魚 對他點右鍵就能獲得獎勵

# 設置
 ## 區域
<br />首先創建一個區域，請在Fishing/Area 裡建立一個 隨意名稱的.json的檔案
<br />接著貼上
```json
{
  "location": "default",
  "fish": {
    "&e&l垃圾魚": 10,
    "&c&l魟魚": 10
  }
}
```

<br />location 代表 AreaAPI 的區域，詳見AreaAPI介紹
<br />fish 代表可以釣到的魚跟機率 數字越高就越容易釣到
<br />**注意** key 同時代表魚的ID跟顯示名稱

## 魚
<br />接著請在 Fishing/Fish 裡創建一個 魚的ID相符的json檔案
<br />例如在這邊 我得創建 `&e&l垃圾魚.json` 與 `&c&l魟魚.json` 2個檔案
<br />裡面貼上以下格式
```json
{
  "type": "GUARDIAN",
  "escapePower": 100,
  "power": 10,
  "exp": 10,
  "dropTables": {
    "ExampleDrop": 10,
    "DiamondDrop": 20
  },
  "mobs": {
    "SkeletonKing": 10,
    "SkeletalKnight": 10
  }
}
```
<br />type 填入魚的樣貌
<br />escapePower 填入魚的最大力氣，上圖中魚的最大力氣為 100
<br />power 填入魚每次恢復的力氣
<br />exp 填入將此魚釣上來 可獲得的經驗值
<br />
<br />接下來是獎勵的部分 記得剛上面說的 釣魚有兩種結果嗎?
```
1. 拉上來的是怪物
2. 拉上來的是魚 對他點右鍵就能獲得獎勵
```
<br />在dropTables中填入對應的 MythicMobs DropTable ID跟其機率
<br />在mobs中填入 對應的MythicMobs 怪物 ID 跟其機率
<br />
<br /> **請確實按照json格式填入，否則無法讀取**

# 素質
<br />所有素質名稱代定 我很不會取名
<br />此插件新增了4種釣魚相關的素質
### 釣魚力量
<br />提升每次拉勾消耗魚的力氣
<br />![](https://media.discordapp.net/attachments/860874523405975562/871690971153313822/unknown.png)
### 釣魚經驗
<br />提升釣魚經驗的獲取量
<br />![](https://cdn.discordapp.com/attachments/860874523405975562/871691325064486932/unknown.png)
### 深海巨獸
<br />提升釣中怪物的機率
<br />![](https://cdn.discordapp.com/attachments/860874523405975562/871691684466004018/unknown.png)
### 魚餌
<br />減少釣魚的等待時間
<br />![](https://cdn.discordapp.com/attachments/860874523405975562/871691935662882826/unknown.png)
### 釣魚等級需求
<br />玩家的釣魚等級必須大於此這個數值 才可使用此物品
<br />![](https://media.discordapp.net/attachments/860874523405975562/871692000850759700/unknown.png)