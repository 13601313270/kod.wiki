
//=================================2014/11/4日===============================================
//=================================kod_db_mysqlDB类runsql方法错误提醒监测======================
//正确的一次请求
//$data = kod_db_mysqlDB::create("user")->runsql("select * from user");
//print_r($data);

//kod_db_mysqlDB::create("user2")->runsql("select * from user");
//数据库【user2】不存在

//kod_db_mysqlDB::create("user")->runsql("select username,password from user2");
//数据库【user】不包含表【user2】

//kod_db_mysqlDB::create("user")->runsql("select username,password3 from user");
//字段【password3】在表【user】中不存在，请检查查询语句【select username,password3 from user】

//kod_db_mysqlDB::create("user")->runsql('delete from user2 where username2="wanghaoran"');
//数据库【user】不包含表【user2】

//kod_db_mysqlDB::create("user")->runsql('delete form user where username2="wanghaoran"');
//'sql语句规范不合法，必须符合【delete from 表名】的格式，检查from是否拼错

//kod_db_mysqlDB::create("user")->runsql('delete from user where username2="wanghaoran"');
//删除语句条件【username2="wanghaoran"】存在问题，请检查查询语句【delete from user where username2="wanghaoran"】的条件部分

//kod_db_mysqlDB::create("user")->runsql('insert into user2 where username2="wanghaoran"');
//数据库【user】不包含表【user2】

//kod_db_mysqlDB::create("user")->runsql('insert into user where username2="wanghaoran"');
//kod_db_mysqlDB::create("user")->runsql('update into from user where username2="wanghaoran"');
//exit;


//=================================2014/11/2日===============================================
//=================================kod_db_mysqlDB类基础功能测试===============================
//测试数据库
//$dbHand = new kod_db_mysqlDB("user");
//$dbHand = new kod_db_mysqlDB();//如果没有写库名称，则使用的是默认数据库，全局变量KOD_COMMENT_MYSQLDB。在kod/include.php定义。

//$dbHand = kod_db_mysqlDB::create("库名称");//也可以使用类方法create来创建。等同于new方法。
//$dbHand = kod_db_mysqlDB::create();//与new方法同理，没有传入库名称则为默认数据库

//create方法提供了更方便的链式操作，更加方便，也不在需要中间变量的定义。
//$dataOfMysql = kod_db_mysqlDB::create("库名称")->runsql("select * from user");

//kod_db_mysqlDB类runsql方法错误提醒监测
//$data = $dbHand->runsql("select username,password from user");

//$data = $dbHand->runsql('delete from user where username="wanghaoran"');
//print_r($data);