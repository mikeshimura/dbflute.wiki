## Or Scope クエリ ##

関数を下記の様に定義する。

    func orquery(cbx *cb.MemberCB){
	    cbx.Query().SetMemberName_Equal("Kezman")
	    cbx.Query().SetMemberName_Equal("aa")
    }

呼び出すのは

	  cb := cb.CreateMemberCB()
	  cb.OrScopeQuery(orquery)
