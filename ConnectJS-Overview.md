# 簡単な説明
使用例と共に簡単に説明します。

テキストボックスに入力された文字を表示する例です。

まずHTMLのbodyにid="intext"のテキストボックスとid="outtext"のdivタグを用意したとします。

```
<input type="text" id="intext"/>
<div id="outtext"></div>
```

id="intext"のテキストボックスに入力された文字をid="outtext"のdivタグに表示する例です。

まず、id="intext"のテキストボックスの入力したものを出力するモジュールとid="outtext"のdivタグへ表示するモジュールを用意します。

```
	// <inout type="text">タグに入力したものを出力するモジュール
	class inputText extends ConnectModule {
		// セットアップ
		setup() {
			// ポート text を追加 (ポート名, IN許可, OUT許可)
			this.addPort("text");  
			// IDが"intext"のテキストボックスの入力時にテキストボックスの値をポート"text"に入れる
			this.elm = document.getElementById("intext");
			var self = this;
			this.elm.addEventListener('input', function() {
				self.port.text = self.elm.value;
			});
		}
		
	}
```

```
	// <div id="outtext">タグへ表示するモジュール
	class outputText extends ConnectModule {
		// セットアップ
		setup() {
			this.elm = document.getElementById("outtext");
			//ポート text を追加 (ポート名, IN許可, OUT許可)
			this.addPort("text");  
		}
		// ポート text に値がセットされたときに動作する setter
		set_text(value) {
			セットされた値を<div id="outtext">タグに表示する
			this.elm.innerText = value;
		}
	}
```

コネクトマネージャと用意したモジュールのオブジェクトを作成します。

```
	// コネクトマネージャ
	var cm = new ConnectManager();
	// <inout type="text">タグに入力したものを出力するモジュール
	var intext = new inputText();
	// <div id="outtext">タグへ表示するモジュール
	var outtext = new outputText();
```

モジュールのポート同士を接続します。

```
	// モジュールのポートを接続する
	// (モジュール1, モジュール1のポート, モジュール2, モジュール2のポート)
	cm.connect(intext, "text", outtext, "text");
```

これで完成です。

一通り動作するサンプルソースです。

```
<!DOCTYPE html>
<html>
	<head>
	<title>Connect JS TEST 1</title> 
	<meta name="viewport" content="width=device-width, initial-scale=1">
	
	<script type='text/javascript' src='connectjs.js'></script>

	<script type="text/javascript">
	
	// <inout type="text">タグに入力したものを出力するモジュール
	class inputText extends ConnectModule {
		// セットアップ
		setup() {
			// ポート text を追加 (ポート名, IN許可, OUT許可)
			this.addPort("text");  
			// IDが"intext"のテキストボックスの入力時にテキストボックスの値をポート"text"に入れる
			this.elm = document.getElementById("intext");
			var self = this;
			this.elm.addEventListener('input', function() {
				self.port.text = self.elm.value;
			});
		}
		
	}
	
	// <div id="outtext">タグへ表示するモジュール
	class outputText extends ConnectModule {
		// セットアップ
		setup() {
			this.elm = document.getElementById("outtext");
			//ポート text を追加 (ポート名, IN許可, OUT許可)
			this.addPort("text");  
		}
		// ポート text に値がセットされたときに動作する setter
		set_text(value) {
			セットされた値を<div id="outtext">タグに表示する
			this.elm.innerText = value;
		}
	}
	
	// bodyのonloadの処理
	function start() {
		
		// コネクトマネージャ
		var cm = new ConnectManager();
		// <inout type="text">タグに入力したものを出力するモジュール
		var intext = new inputText();
		// <div id="outtext">タグへ表示するモジュール
		var outtext = new outputText();
		
		// モジュールのポートを接続する
		// (モジュール1, モジュール1のポート, モジュール2, モジュール2のポート)
		cm.connect(intext, "text", outtext, "text");
		
		// 試しに値を直接入れてみる
		outtext.port.text = "ここに入力した値が表示される";
	}
	
	</script>

</head>
<body onload="start();">
<input type="text" id="intext"/>
<div id="outtext"></div>
</body>
</html>
```


# リファレンス

## Class ConnectManager

### Method
モジュールの接続を管理するクラス。
接続されたモジュールはこのクラスを管理してポートの通信を行う。
| method name | description | parameter | return |
| --- | --- | --- | --- |
| connect(module1, port1, module2, port2) | モジュールのポートどうしを接続する | module1 モジュール1のオブジェクト<br/>port1 モジュール1のポート名<br/>module1 モジュール2のオブジェクト<br/>port1 モジュール2のポート名 | |

## Class ConnectModule
モジュールのクラス。
このクラスを継承してモジュールを作成する。
### Method
| method name | description | parameter | return |
| --- | --- | --- | --- |
| constructor() | コンストラクタ | 継承されたクラスでコンストラクタをオーバーライドする場合は、必ず最初に「super();」を実行する。<br />基本的にコンストラクタをオーバーライドすることは非推奨 | |
| setup() | クラス初期化時に実行される処理 | クラスの初期化時にコントラクタから実行されるメソッド。<br />継承されたクラスで初期化時に処理を行いたい場合にオーバーライドして使用する。 | |
| addPort(port, portIn, portOut) | ポートの追加 | port ポート名<br/>portIn ポートの入力の許可をtrue/falseで指定（省略時はtrue）<br/>portIn ポートの出力の許可をtrue/falseで指定（省略時はtrue） | |
| set_(ポート名) | ポートに値がセットされた時に実行される処理を定義するメソッド（ポートに対してのsetter） | value セットされた値 | |

