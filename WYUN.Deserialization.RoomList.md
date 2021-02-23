`roomList`メッセージの追加情報に対応するデシリアライザクラスです。
## メソッド
### `RoomList`
`RoomList()`  
コンストラクタです。空のリストを作成します。
### `Add`
`void Add(WYUN.Queries.CreateQuery item)`  
リストにルームの情報を追加します。  
`item`には追加するルーム情報を、[`WYUN.Queries.CreateQuery`](WYUN.Queries.Create)によって指定します。引数の型は将来的に変更される可能性があります。
### `Remove`
`void Remove(WYUN.Queries.CreateQuery item)`  
リストからルームの情報を削除します。  
`item`には削除するルーム情報を、[`WYUN.Queries.CreateQuery`](WYUN.Queries.Create)によって指定します。引数の型は将来的に変更される可能性があります。
## プロパティ
### `rooms`
`List<WYUN.Queries.CreateQuery> rooms`  
ルーム情報のリストです。ジェネリック型引数[`WYUN.Queries.CreateQuery`](WYUN.Queries.Create)は、将来的に変更される可能性があります。