# Delete (刪除待播歌曲) (DoCrazyKTV_Action)


**服務器位址:**

`http://127.0.0.1:22231`

##

**參數:**

state=Delete

value=Song_PrimaryKey

##

**返回類型:**

`application/json`

##

**返回資料:**

`空的 JSON 陣列`

##

**執行結果或錯誤返回:**

`空的 JSON 陣列`

##

**執行範例:**

執行刪除歌曲編號為 200003 的待播歌曲:

`http://127.0.0.1:22231/DoCrazyKTV_Action?state=Delete&value=200003`