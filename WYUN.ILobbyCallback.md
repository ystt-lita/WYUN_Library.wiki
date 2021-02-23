ロビー内メッセージを受け取った時に呼び出されるコールバックメソッドを実装するインターフェイスです。
## メソッド
### `JoindLobby`
`void JoinedLobby()`  
`joinedLobby`メッセージを受け取った時に呼び出されます。
### `LeftLobby`
`void LeftLobby()`  
`leftLobby`メッセージを受け取った時に呼び出されます。
### `UpdatedRoomList`
`void UpdatedRoomList(string rList)`  
`roomList`メッセージを受け取った時に呼び出されます。  
`rList`にはJSON形式のテキストが格納されています。[`WYUN.Deserialization.RoomList`](WYUN.Deserialization#RoomList)クラスにデシリアライズできます。詳しくは該当クラスおよび[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ロビー内状態#roomList)を確認してください。
### `UpdatedLobbyMember`
`void UpdatedLobbyMember(string mList)`  
`lobbyMember`メッセージを受け取った時に呼び出されます。  
`mList`にはJSON形式のテキストが格納されています。[`WYUN.Deserialization.MemberList`](WYUN.Deserialization#MemberList)クラスにデシリアライズできます。詳しくは該当クラスおよび[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ロビー内状態#lobbyMember)を確認してください。
### `ServerError`
`void ServerError(string error)`  
`error`メッセージを受け取った時に呼び出されます。  
`error`にはサーバーからのエラーメッセージが格納されています。詳しくは[WYUN Serverの該当メッセージ](https://github.com/ystt-lita/WYUN_Server/wiki/ロビー内状態#error)を確認してください。
