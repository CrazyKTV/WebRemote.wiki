# FavoriteUser (最愛用戶查詢)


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
    "User_Id": "value",

    "User_Name": "value"
  }
]
```

##

**查無資料或錯誤返回:**

`空的 JSON 陣列`

##

**查詢範例:**

查詢前 10000 筆最愛用戶:

`http://127.0.0.1:22231/FavoriteUser?rows=10000`