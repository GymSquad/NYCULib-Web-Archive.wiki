## Welcome to the NYCULib-Web-Archive wiki!

## Check point `1/31`

Commit Id `66317df5c240dcc8ff269b9828ef913702027371`

### 前端

- 完成度：70% 

- 主頁
  
    - 基本的navbar和collapse bar還有連結都有做了，這些應該也是最主要會需要用到的前端架構

    - 前端目前只有連結的那些小卡是會從資料庫撈資料（假資料），其他目前都還是寫死的。 

- 塞資料的頁面   


### 資料庫

- Postgresql


### Deploy

我們目前人還不在學校，無法deploy到學校的伺服器，但是我們有先在vercel上面測試deply

- [主頁](https://nycu-lib-web-archive-eqkv.vercel.app/)
- [塞資料](https://nycu-lib-web-archive-eqkv.vercel.app/admin/add-record)

    - 我們是使用ISR，目前在上面deploy的版本為10秒更新一次，所以如果要測試的話，加完資料後可能要等一下再重整頁面
