## In Scope クエリ ##

下記の様に、df.List型の変数を作成してそれにSetする。
型は、項目に見合った型にする。（Null対応型にする必要はない）

	lst:=new(df.List)
	lst.Add(1)
	lst.Add(2)
	lst.Add(3)
	cb.Query().SetMemberId_InScope(lst)
