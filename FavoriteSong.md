# FavoriteSong (最愛歌曲查詢)


**服務器位址:**

`http://127.0.0.1:22231`

##

**參數:**

user=用戶ID

page=頁數

rows=項目數量

##

**返回類型:**

`application/json`

##

**返回資料:**

`"Song_Id", "Song_SongName", "Song_Singer", "Song_WordCount", "Song_Lang", "Song_SongStroke"`

##

**查無資料或錯誤返回:**

`[{"Error":"Message"}]`

##

**查詢範例:**

查詢用戶 ID 為 0001 的最愛歌曲 (須先登入 ID 為 0001 的最愛用戶才能查詢歌曲):

`http://127.0.0.1:22231/FavoriteLogin?user=0001`

`http://127.0.0.1:22231/FavoriteSong?rows=50&user=0001&page=0`