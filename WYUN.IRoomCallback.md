ルーム内メッセージを受け取った時に呼び出されるコールバックメソッドを実装するインターフェイスです。
## メソッド
### `JoinedRoom`
`void JoinedRoom()`  
`joinedRoom`メッセージを受け取った時に呼び出されます。
### `LeftRoom`
`void LeftRoom()`  
`leftRoom`メッセージを受け取った時に呼び出されます。
### `UpdatedRoomMember`
`void UpdatedRoomMember(string members)`  
`roomMember`メッセージを受け取った時に呼び出されます。  
`members`にはJSON形式のテキストが格納されています。[`WYUN.Deserialization.MemberList`](WYUN.Deserialization#MemberList)クラスにデシリアライズできます。詳しくは該当クラスおよび[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ルーム内状態#roomMember)を確認してください。
### `UpdatedRoomOption`
`void UpdatedRoomOption(string option)`  
`roomOption`メッセージを受け取った時に呼び出されます。  
`option`にはJSON形式のテキストが格納されています。[`WYUN.Queries.CreateQuery`](WYUN.Queries#CreateQuery)クラスにデシリアライズできます。詳しくは該当クラスおよび[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ルーム内状態#roomOption)を確認してください。
### `MessageReceived`
`void MessageReceived(string message)`  
`tell`メッセージを受け取った時に呼び出されます。  
`message`にはカンマ区切りで送信者の名前、メッセージ本体が格納されています。詳しくは[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ルーム内状態#tell)を確認してください。
### `ServerError`
`void ServerError(string error)`  
`error`メッセージを受け取った時に呼び出されます。  
`error`にはサーバーからのエラーメッセージが格納されています。詳しくは[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ルーム内状態#error)を確認してください。