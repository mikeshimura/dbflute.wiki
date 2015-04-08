このWikiでは、dbflute の go versionについての情報を提供します。

DBFluteエンジンは、JAVAバージョンのものに、Go機能を追加して使用しているので、Javaのソースコードも作成され、内部で使用されます。
Javaのソースコードの生成場所は変更しても構いません。

[Install方法リンク](https://github.com/mikeshimura/dbflute/wiki/Install)

[使用方法例](https://github.com/mikeshimura/dbflute/wiki/Tutorial)

各データベースの項目対応表は下記です。
[Postgresql](https://github.com/mikeshimura/dbflute/wiki/postgres)
[Mysql](https://github.com/mikeshimura/dbflute/wiki/mysql)
[SQL Server](https://github.com/mikeshimura/dbflute/wiki/sqlserver)

## 現在の機能 ##

- 対応データベースはPostgresql,Mysql,Sqlserverです。
- 単独テーブルのSelectList,Insert,Update,Deleteをサポート
- VersionNoによるUpdateはサポート
- CommonColumnは未サポート（対応予定）
- 複数テーブルのJoinは未サポート（対応予定）Outside SQLでカバー願います。
- 検索条件は、単独テーブル内の項目であればLikeを含めて概ね対応。
- Outside SQL（Two Way SQL)については、IF,ELSE、BEGINまで対応。FORは未サポート
- Outside SQL IF文の評価内容については、日時関数未サポート（Nullチェックのみ対応）。　関数呼び出しも未サポート
- なおJAVAバージョンのOutsideSQLと違い、Bhv内にFile情報を保持せず、pmb内に保持しています。このためpmb作成が必須となっています。
- SelectList()で返される ResultSetで　Get(0)などとやると返されるのは、interface{}型なので、entity型に変換が必要です。
- pmbにSelectList(),Execute()関数を実装しているので、これで呼び出します。
- Transactionは、自分で作成し呼び出しパラメータに設定します。
- 実行時のReturnされるerror内容により、tx.Commit()かt.RollBack()を自分で呼び出します。
- Logは SeeLogを使用しています。 Windows環境では、LogはUTF8ではConsoleで文字化けするので、　log.ErrorConv()等　Convの付いたMethodを呼べば、文字種変換を行います。