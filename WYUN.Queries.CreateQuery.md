`create`クエリに対応するシリアライザクラスです。
## メソッド
### `CreateQuery`
`CreateQuery(string name, long limit, string owner, bool withQuery = false)`  
コンストラクタです。  
`name`には作成するルームの名前を指定します。 
`limit`には作成するルームの参加上限人数を指定します。  
`owner`にはルームを作成したユーザの名前を指定します。  
`withQuery`は[`query`](#query)フィールドを含めるか否かを指定します。デフォルトでは含めません。
## プロパティ
### `query`
クエリ名を表します。デフォルトではnullで、コンストラクタの`withQuery`をtrueに指定したときに`"create"`を格納します。
### `name`
ルームの名前です。
### `limit`
ルームの参加上限人数です。
### `owner`
ルームを作成したユーザの名前です。
## その他
[`roomOption`メッセージの追加情報](https://github.com/ystt-lita/WYUN_Server/wiki/ルーム内状態#roomOption)のデシリアライザとして利用できます。将来的に`WYUN.Deserialization.RoomOption`に分離される可能性があります。