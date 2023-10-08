Welcome to the UniKeyChainAccess wiki!<br>
アプリが削除されたりしても保存しておける機能になります<br>
キーチェーンへ保存してますが外部ライブラリなどは一切使用していないので保守性としては悪くないと思います<br>
※ただ、Apple側でキーチェーン周りの仕様変更がされたりした場合には都度対応する必要があります<br>

### ダウンロード
下記ダウンロード後Unityへインポート<br>
After downloading the following, import it into Unity.<br>
[UniKeyChainAccess.unitypackage](https://github.com/Mikan31-ama/UniKeyChainAccess/raw/master/UniKeyChainAccess.unitypackage)<br>


### 準備1
KeyChainAccessBuildPostProcessor.cs<br>
以下のコードを使用しているXCodeのバージョンに応じて変更してください<br>
`proj.AddBuildProperty(xcodeTarget, "SWIFT_VERSION", "5.7");`<br>
[XCodeとSwiftのバージョン対応表](https://developer.apple.com/jp/support/xcode/)<br>

### 準備2
SaveData.cs<br>
他プロジェクトやに既にキーチェーンへ保存されているものと競合を起こさないためにも一意な文字列を指定しましょう<br>
※責任は自己責任でお願いします<br>
`KeyChain.productUniqueId = "productUniqueId";`<br>

### 使い方
※クラスデータの対応となっており、構造体は対応してないです
SaveData.cs<br>
* 保存<br>
Save関数を使用してデータを保存します<br>
`bool isSaved = SaveData.Save("dataKey", "data")`<br>
引数1：データへアクセスするためのキー<br>
引数2：データ文字列<br>
戻り値：保存に成功した場合はtrue / 保存に失敗した場合はfalse<br>
※保存したいデータをjsonへパースしたものを保存してます<br>
　暗号化に関しては各プロジェクトなどで選定したりもあると思うので本パッケージでは実装していません<br>
　そのまま使用すると暗号化せずに保存することになるので注意しましょう<br>

* 読み込み<br>
`T loadData = SaveData.Load<T>("dataKey")`<br>
引数1：データへアクセスするためのキー<br>
戻り値：読み込みに成功した場合はデータT / 読み込みに失敗した場合はnull<br>


* 削除<br>
`bool isDeleted = SaveData.Delete("dataKey", "data")`<br>
引数1：データへアクセスするためのキー<br>
戻り値：保存に成功した場合はtrue / 保存に失敗した場合はfalse<br>






