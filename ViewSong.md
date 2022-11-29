# ViewSong (待播清單查詢)


**服務器位址:**

`http://127.0.0.1:22231`

##

**參數:**

page=頁數

rows=項目數量

##

**返回類型:**

`application/json`

##

**返回資料:**

```
[
  {
    "Song_Id": "value",

    "Song_Lang": "value",

    "Song_Singer": "value",

    "Song_SongName": "value",

    "Song_WordCount": "value",

    "Song_PrimaryKey": "value"
  }
]
```

##

**查無資料:**

`空的 JSON 陣列`

##

**查詢範例:**

查詢前 30 筆待播歌曲:

`http://127.0.0.1:22231/ViewSong?rows=30&page=0`