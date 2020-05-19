# AddFavoriteSong (新增最愛歌曲)


**服務器位址:**

`http://127.0.0.1:22231`

##

**參數:**

user=用戶ID

value=歌曲編號 (無此參數時則為現正播放歌曲)

##

**返回類型:**

`application/json`

##

**返回資料:**

`空的 JSON 陣列`

##

**查無資料或錯誤返回:**

`空的 JSON 陣列`

##

**執行範例:**

將歌曲編號為 100001 的歌曲加入用戶 ID 為 0001 的最愛歌曲 (須先登入 ID 為 0001 的最愛用戶才能查詢歌曲):

`http://127.0.0.1:22231/FavoriteLogin?user=0001`

`http://127.0.0.1:22231/AddFavoriteSong?user=0001&value=100001`

將現正播放歌曲加入用戶 ID 為 0001 的最愛歌曲 (須先登入 ID 為 0001 的最愛用戶才能查詢歌曲):

`http://127.0.0.1:22231/FavoriteLogin?user=0001`

`http://127.0.0.1:22231/AddFavoriteSong?user=0001`

`http://127.0.0.1:22231/FavoriteSong?rows=50&user=0001&page=0`