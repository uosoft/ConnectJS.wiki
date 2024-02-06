# Class ConnectManager

## Method
モジュールの接続を管理するクラス。
接続されたモジュールはこのクラスを管理してポートの通信を行う。
| method name | description | parameter | return |
| --- | --- | --- | --- |
| connect(module1, port1, module2, port2) | モジュールのポートどうしを接続する | module1 モジュール1のオブジェクト<br/>port1 モジュール1のポート名<br/>module1 モジュール2のオブジェクト<br/>port1 モジュール2のポート名 | |

# Class ConnectModule
モジュールのクラス。
このクラスを継承してモジュールを作成する。
## Method
| method name | description | parameter | return |
| --- | --- | --- | --- |
| setup() | クラス初期化時処理 | クラスの初期化時にコントラクタから実行されるメソッド。<br />継承されたクラスで初期化時に処理を行いたい場合にオーバーライドして使用する。 | |
| addPort(port, portIn, portOut) | ポートの追加 | port ポート名<br/>portIn ポートの入力の許可をtrue/falseで指定（省略時はtrue）<br/>portIn ポートの出力の許可をtrue/falseで指定（省略時はtrue） | |
