# prototypeUnoで拡張された関数や変数
  
prototypeUno.jsxは10年位前に作った奴で、After effects用のScriptライブラリーです。  
prototypeを使って機能拡張してあるので、コーディングが極めて楽になります。 

例えば使っていない平面フッテージを集めるスクリプトが以下のコードで実現できます。  

```
app.beginUndo();
var f = app.project.folder("使ってない平面");//フォルダアイテムを作成
app.project.getSolid().interate(
	function(t){
		if ( t.noneUsed()) t.parentFolder = f;
	}
);
app.endUndo();
```
簡単なintetaterを実装しているので極めて簡単にコーディングできます。  

# 関数・変数の一覧
| Object                                                 | name                | type     | Result                                | 説明                                                                        | 
| ------------------------------------------------------ | ------------------- | -------- | ------------------------------------- | --------------------------------------------------------------------------- | 
| Application                                            | uno                 | Object   | {"version":"2.00","madeby":"bry-ful"} | ロード確認用の変数                                                          | 
| String                                                 | getParent()         | function | String                                | 親フォルダのパス文字列を取り出す。                                          | 
| String                                                 | changeExt()         | function | String                                | 指定した書拡張子に変更（dotを必ず入れること）空文字を入れれば拡張子の消去。 | 
| String                                                 | getName()           | function | String                                | ファイル名のみ取り出す（拡張子付き）                                        | 
| String<br>File                                         | getExt()            | function | String                                | 拡張子のみを取り出す。                                                      | 
| String<br>File                                         | getNameWithoutExt() | function | String                                | 拡張子なしのファイル名を取り出す。                                          | 
| String                                                 | replaceAll(src,dst) | function | String                                | 文字の置換。（全ての一致した部分を置換）                                    | 
| String                                                 | trim()              | function | String                                | 文字列の前後の空白・改行コードを取り除く                                    | 
| String                                                 | lineToArray()       | function | Array                                 | 文字列を改行ごとに配列に変換                                                | 
| Array                                                  | toLineStr()         | function | String                                | 配列を改行区切りの文字列に変換                                              | 
| Array                                                  | indexIn(idx)        | function | Boolean                               | 指定した番号が配列の要素数内であればtrueを返す。                            | 
| Array                                                  | clear()             | function | Array (return this;)                  | 配列をクリア（要素数を０に)                                                 | 
| Array                                                  | clone()             | function | Array                                 | 配列を複製                                                                  | 
| Array                                                  | first()             | function | var                                   | 配列の先頭を取り出す                                                        | 
| Array                                                  | last()              | function | var                                   | 配列の最後を取り出す                                                        | 
| Array                                                  | removeAt(idx)       | function | var                                   | 指定したインデックス番号の要素を削除                                        | 
| Array                                                  | swap(s,d)           | function | Array                                 | 指定したインデックス番号で要素を入れ替える                                  | 
| ItemCollection<br>LayerCollection                      | toArray()           | function | Array                                 | コレクションを普通の配列に変換                                              | 
| Array                                                  | toArray()           | function | Array                                 | 配列自身を返す。                                                            | 
| String                                                 | toArray()           | function | Array                                 | 文字列を１文字１文字で配列に変換                                            | 
| Number                                                 | zero3()             | function | String                                | 値を先頭を０で埋めて３桁して文字列に変換。                                  | 
| Number                                                 | zero4()             | function | String                                | 値を先頭を０で埋めて４桁して文字列に変換。                                  | 
| File                                                   | saveText(str)       | function | Boolean                               | 文字列を書き込む                                                            | 
| String                                                 | save(File or Sring) | function | Boolean                               | 文字列を書き込む                                                            | 
| Array<br>ItemCollection<br>LayerCollection<br>Property | interate(func)      | function | None                                  | Interate関数。fnc(要素,そのインデックス)                                    | 
| FootageItem<br>CompItem<br>FolderItem                  | isSound()           | isSound  | Boolean                               | wav等のサウンドフッテージならtrue                                           | 
| FootageItem<br>CompItem<br>FolderItem                  | isSolid()           | isSound  | Boolean                               | 平面フッテージならtrue                                                      | 
| FootageItem<br>CompItem<br>FolderItem                  | isStill()           | isSound  | Boolean                               | 静止画フッテージならtrue                                                    | 
| FootageItem<br>CompItem<br>FolderItem                  | isSequence()        | isSound  | Boolean                               | 動画フッテージならtrue                                                      | 
| FootageItem<br>CompItem<br>FolderItem                  | isSequence()        | isSound  | Boolean                               | 動画フッテージならtrue                                                      | 
| FootageItem<br>CompItem<br>FolderItem                  | isComp()            | isSound  | Boolean                               | コンポジションならtrue                                                      | 
| FootageItem<br>CompItem<br>FolderItem                  | isFolder()          | isSound  | Boolean                               | フォルダーアイテムならtrue                                                  | 
| FootageItem<br>CompItem<br>FolderItem                  | isNotStill()        | isSound  | Boolean                               | 秒数を持たないアイテム(CompItem動画フッテージ以外)ならtrue                  | 