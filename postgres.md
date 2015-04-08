
| データベース項目  | Not Null         |Null  |
| ------------- |:-----------------:| :-----------------:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
int|int64|sql.NullInt64


PostgreSQL_int1=int64_sql.NullInt64
PostgreSQL_int2=int64_sql.NullInt64
PostgreSQL_int4=int64_sql.NullInt64
PostgreSQL_int8=int64_sql.NullInt64
PostgreSQL_serial=int64_sql.NullInt64
PostgreSQL_bigserial=int64_sql.NullInt64
PostgreSQL_float4=float64_sql.NullFloat64
PostgreSQL_float8=float64_sql.NullFloat64
PostgreSQL_numeric=df.Numeric_df.NullNumeric
PostgreSQL_money=df.Numeric_df.NullNumeric
PostgreSQL_bool=bool_sql.NullBool
PostgreSQL_varchar=string_df.NullString
PostgreSQL_char=string_df.NullString
PostgreSQL_text=string_df.NullString
PostgreSQL_bpchar=string_df.NullString
PostgreSQL_date=df.Date_df.NullDate
PostgreSQL_datetz=df.Date_df.NullDate
PostgreSQL_time=time.Time_pq.NullTime
PostgreSQL_timetz=time.Time_pq.NullTime
PostgreSQL_timestamp=df.Timestamp_df.NullTimestamp
PostgreSQL_timestamptz=df.Timestamp_df.NullTimestamp
PostgreSQL_bytea=[]byte_[]byte