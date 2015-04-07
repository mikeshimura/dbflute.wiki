このWikiでは、dbflute の go versionについての情報を提供します。

DBFluteエンジンは、JAVAバージョンのものに、Go機能を追加して使用しているので、Javaのソースコードも作成され、内部で使用されます。
Javaのソースコードの生成場所は変更しても構いません。

[Install方法リンク](https://github.com/mikeshimura/dbflute/wiki/Install)


## 現在の機能 ##

- 対応データベースはPostgresql,Mysql,Sqlserver
- 単独テーブルのSelectList,Insert,Update,Delete
- VersionNoによるUpdateはサポート
- CommonColumnは未サポート（対応予定）
- 複数テーブルのJoinは未サポート（対応予定）Outside SQLでカバー願います。
- 検索条件は、単独テーブル内の項目であればLikeを含めて概ね対応。
- Outside SQL（Two Way SQL)については、IF,ELSE、BEGINまで対応。FORは未サポート
- Outside SQL IF文の評価内容については、日時関数未サポート（Nullチェックのみ対応）。　関数呼び出しも未サポート
- なおJAVAバージョンのOutsideSQLと違い、Bhv内にFile情報を保持せず、pmb内に保持している。このためpmb作成が必須となっている。
- pmbにSelectList(),Execute()関数を実装しているので、これで呼び出す。