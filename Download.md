下記リンクからDownloadして下さい。

[dbflute go engine Version 0.1.1](https://github.com/mikeshimura/dbflute/wiki/dist/dbflute-go-0.1.1.zip )

Verion 0.1.0からの変更点
QueryUpdate, QueryDeleteに対応
その他バグフィックス

Verion 0.0.1からの変更点

df｡NullString型を止め、sql｡NullString型の使用にした。
ConditionBeanのQuery　呼び出しをJava版に合わせて、プロパティから関数に変更。
SqlServerで、Two Way Sqlの　Entity自動作成時にDate型が　sql｡NullStringになってしまう不具合がありますが、これは 型をコメントで強制指定して対応して下さい。

Insert,Update,Deleteの引数に　df｡Context型を追加。これは CommonColumn設定時に使用しますので、CommonColumnの設定をしない場合は　nil で呼び出して下さい。

Join (Relation)に対応しました。検索条件に使用できますし、SetupSelectで関連テーブルのデータ取得も出来ます。

InScope クエリ、 OrScope　クエリに対応。

FetchFirstに対応。

SelectCountに対応。
