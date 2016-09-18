##$sqlite是数据库服务对象，可以进行数据库增、删、改、查等操作
### $sqliteopenDB()创建数据库，参数为json类型，db为数据库名字。
##### 代码演示
    var param = {
		db : 'qq.db'
	}
    $sqlite.openDB(param);

### $sqlite.execSql()方法用来执行SQL语句，创建表结构。
##### 代码演示
    var sql = "CREATE TABLE person (_id INTEGER PRIMARY KEY AUTOINCREMENT, name VARCHAR, xclass VARCHAR)";
	var param = {
		db : 'qq.db',
		sql : sql
	}
    $sqlite.execSql(param);

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24camera)