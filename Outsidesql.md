## OutsideSQL（Two Way SQL)について ##

sql ファイルは、bhv フォルダーの下に、sql フォルダーを作り、その中に作成します。

ファイル名は、java の 場合と同様 XxxBhv_Xxxxx.sqlとします。
（javaのDBFluteエンジンをそのまま使用している為）

pmbは必ず自動作成にします。

また　SelectListの場合は、entityも必ず自動作成にします。

自動作成された　pmb内に ファイルの情報を保持しています。

呼び出しは xxxPmb.SelectList(tx) か　xxxPmb.Execute(tx)になります。

なおHeroku等 GOPATHが設定できない場合は、環境変数のSQLPATHに sqlファイルのある PATHを設定して下さい。これが優先されます。
