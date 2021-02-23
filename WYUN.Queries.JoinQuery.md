`join`クエリに対応するシリアライザクラスです。
## メソッド
### `JoinQuery`
`JoinQuery(stirng name, bool withQuery=true)`  
コンストラクタです。  
`name`には参加するルームの名前を指定します。  
`withQuery`は[`query`](#query)フィールドを含めるか否かを指定します。デフォルトでは含めません。
## プロパティ
### `query`
クエリ名を表します。デフォルトではnullで、コンストラクタの`withQuery`をtrueに指定したときに`"join"`を格納します。
### `name`
参加するルームの名前を表します。