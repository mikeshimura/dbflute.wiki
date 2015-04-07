## 使用出来るDatatype ##

outside SQLのpmbのパラメータは、下記のDatatypeのみ使用可能です。

## 文字型 ##

string, sql.NullString

## 数値型 ##

int64, sql.NullInt64, float64, sql.Float64
df.Numeric, df.NullNumeric ([Numericについてリンク](https://github.com/mikeshimura/dbflute/wiki/Numeric)）

## 論理型 ##

bool, sql.NullBool

## 日付・時刻型 ##

time.Time, pq.NullTime, df.Date, df.NullDate, df.Timestamp, df.NullTimestamp

なおMysqlの場合は下記使用

df.MysqlTime, df.MysqlNullTime, df.MysqlDate, df.MysqlNullDate, df.MysqlTimestamp, df.MysqlNullTImestamp

## Byte Array ##

[]byte