# QueryImageServerPort (查詢圖庫檔案服務器 Port)


**服務器位址:**

`http://127.0.0.1:22231`

##

**參數:**

value=GetPort (GetPort 為取得圖庫檔案服務器 Port)

##

**返回類型:**

`application/json`

##

**返回資料:**

```

[
  {
    "Port": "22301"
  }
]

```

##

**查無資料或錯誤返回:**

`空的 JSON 陣列`

##

**查詢範例:**

查詢目前點歌台狀態:

`http://127.0.0.1:22231/QueryImageServerPort?value=GetPort`