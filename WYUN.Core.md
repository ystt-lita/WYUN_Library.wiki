主にサーバーとの通信と、コールバックメソッドの呼び出しを担当する静的クラスです。
## メソッド
サーバーの状態により呼び出せるメソッドが限られます。
### 接続前
サーバーに接続しロビーに入る前の状態です。
#### `Connect`
`void Connect()`  
`void Connect(AppSettings settings)`
サーバーに接続します。引数なしの版は[`settings`](#settings)を用いて接続します。