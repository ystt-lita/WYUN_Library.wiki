主にサーバーとの通信と、コールバックメソッドの呼び出しを担当する静的クラスです。
## メソッド
サーバーの状態により呼び出せるメソッドが限られます。  
状態に応じた呼び出せるメソッド以外を呼び出すと例外が送出されます。アプリケーション側で適切に処理してください。
### 共通
どの状態でも無制限に呼び出せるメソッドです。
#### `AddLobbyCallback`
`void AddLobbyCallback(ILobbyCallback lobby)`  
ロビー内メッセージを受け取った際のコールバックを登録します。  
`lobby`にはコールバックメソッドを実装したクラスのインスタンスを指定します。
#### `AddRoomCallback`
`void AddRoomCallback(IRoomCallback room)`  
ルーム内メッセージを受け取った際のコールバックを登録します。  
`room`にはコールバックメソッドを実装したクラスのインスタンスを指定します。
#### `Exit`
`void Exit()`  
サーバーに接続している場合、`exit`クエリによる退出処理を行います。接続していない場合はなにも行いません。  
### 接続前
サーバーに接続しロビーに入る前の状態です。
#### `Connect`
`void Connect()`  
`void Connect(AppSettings settings)`  
サーバーに接続します。  
`settings`には接続時の設定を指定します。引数なしの版は[`settings`](#settings)を用いて接続します。  
引数を[`settings`](#settings)に上書きし、正常に接続が完了した場合ロビーに接続します。
### ロビー内
ロビーに接続した状態です。
#### `CreateAndJoinRoom`
`void CreateAndJoinRoom(string name, long limit)`  
サーバーにルームの作成・参加要求を行います。  
`name`には作成するルームの名前を指定します。  
`limit`には作成するルームの参加上限人数を指定します。
#### `JoinRoom`
`void JoinRoom(string name)`  
サーバーにルームへの参加要求を行います。  
`name`には参加するルーム名を指定します。
#### `RefreshRoomList`
`void RefreshRoomList()`  
ロビー内に存在するルームの一覧をサーバーに要求します。
### ルーム内
ルームに参加した状態です。
#### `RequestRoomOption`
`void RequestRoomOpion()`  
現在参加しているルームの情報を要求します。
#### `RequestRoomMember`
`void RequestRoomMember()`  
現在参加しているルームの参加者一覧を要求します。
#### `LeaveRoom`
`void LeaveRoom()`  
現在参加しているルームからの退出を要求します。
#### `Tell`
`void Tell(string name, string body)`  
ルームに参加しているユーザーの1人にメッセージを送信します。  
`name`には送信先のユーザー名を指定します。  
`body`にはメッセージの内容を指定します。
#### `Broad`
`void Broad(string body)`  
ルームに参加している全てのユーザーにメッセージを送信します。
`body`にはメッセージの内容を指定します。
## プロパティ
### `state`
`ServerState state`  
このプロパティは読み取り専用です。  
現在のサーバーの状態です。詳しくは[WYUN.ServerState](WYUN.ServerState)を確認してください。
### `settings`
`AppSettings settings`  
サーバー接続時の設定です。悔しくは[WYUN.AppSettings](WYUN.AppSettings)を確認してください。