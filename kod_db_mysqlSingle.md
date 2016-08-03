#初始化
继承`kod_db_mysqlSingle`类，并且定义`tableName`、`key `、`keyDataType`三个属性，分别代表表名，主键字段和主键类型。
> 三个属性推荐使用`protected `类型的

```
class baiduBack extends kod_db_mysqlSingle{
	protected $tableName = 'baiduBack';
	protected $key = 'keyWord';
	protected $keyDataType = 'varchar';
} 
```

这样就拥有了一个操作数据库表的类了

#常用的操作
##权限限制

操作              |	作用                   | 类型          |
-----------------|------------------------|---------------|
getByKey         |通过主键的值，获取一条记录   | public       |
getList          |按条件返回一次select查询结果| protected    |
insert           |插入一条记录			      | protected    |
update           |修改记录			         | protected    |
deleteById       |删除一条记录			      | protected    |
deleteByIds      |删除若干条记录			      | protected    |
delete           |根据条件删除所有记录        | protected    |

除了`getByKey`方法，其余的方法都是**protected**类型的，这么做是处于安全保证，不允许外部直接调用，一旦外部调用了错误的delete，也许会造成整个数据库清除。所以必须由业务工程师封装public类型的命令，可控的放开一部分操作，并对操作进行限制。

例如：

```
class baiduBack extends kod_db_mysqlSingle{
	protected $tableName = 'baiduBack';
	protected $key = 'keyWord';
	protected $keyDataType = 'varchar';
	
	//有限制的放开更新操作
	public function update($where,$params){
		//对修改id增加了限制
		unset($params['id']);
		return parent::update($where,$params);
	}
	
	//有限制的放开插入操作
	public function insert($params,$mysql_insert_id = false){
		//限制了id的手动添加，保证使用自增生成id
		unset($params['id']);
		
		//限制了手动指定创建时间字段
		unset($params['ctime']);
		
		return parent::update($where,$params);
	}

	//因为我不想暴露delete操作，所以没有复写并公开delete操作
	
} 

```
>如果希望封闭操作，建议放开的操作，设置为final类型
>
```
class baiduBack extends kod_db_mysqlSingle{
	protected $tableName = 'baiduBack';
	protected $key = 'keyWord';
	protected $keyDataType = 'varchar';
	//update函数设置为final类型，不允许再修改
	final public function update($where,$params){
		unset($params['id']);
		return parent::update($where,$params);
	}
}
```
>


##操作函数列表
###getList

getList的作用是查询数据表的符合条件的记录的方法，是protected类型的函数，供开发者封装成自定义的public类型的接口供外部使用，外部并不能直接使用getList，这是为了限制外部查询权限造成不可控的越界。

getList函数接收一个条件参数，`getList($arr)`，$arr用来说明调用条件。

```
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';
	
	//查询所有女性用户
	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}
$userHandle = new user();
//调用刚才定义的函数
$users = $userHandle->getFemale();
```
>系统封装了链式操作
>
```
$userHandle = new user();
$users = $userHandle->getFemale();
```
两句可以合并为
>
```
$users = user::create()->getFemale();
```

getList的这个参数$arr松散的灵活的传入方式，只要是能够确定逻辑唯一性的方式，这个函数都支持，
例如
#####1、传递sql串
```
getList("SELECT ticket from user where username='wanghaoran'");
```
#####2、只传递where部分的sql
```
getList("username='wanghaoran' and password='wanghaoran'");
```
#####3、按照值的相等获取（这也是最常用的方法）
```
getList(array(
	"username"=>"lvjinlong",
	"password"=>"lvjinlong",
));
```
如果是不相等，可以在字段后面加上!

```
//titlepic不为空的数据
getList(array(
	'titlepic!'=>'',
));
```
#####4、复杂条件的where部分查询
```
getList(array(
	'where'=>'date>"2016-06-13"',
));
```
多个条件的时候

```
getList(array(
	'where'=>array(
		'date>"2016-06-13"',
		'name like "%wang%"',
	)
));
```
#####5、按照值的相等获取，并且设置orderBy或者limit条件的时候
```
//where可以存放更为复杂的筛选条件
getList(array(
	'where'=>array(
		'date>"2016-06-13"',
		'name like "%wang%"',
	)
	"orderBy"=>"username desc",
	'limit'=>100,
));
```
```
//当然where也可以存放着键值对筛选条件
$result = $userHandle->getList(array(
	"where"=>array(
		"username"=>"wanghaoran",
		"password"=>"*****",
	),
	"orderBy"=>"username desc",
	'limit'=>100,
));
```
也可以把键值对型筛选条件从where中提取出来，化为一维数组(username和password)

```
$result = $userHandle->getList(array(
	"username"=>"wanghaoran",
	"password"=>"*****",
	"orderBy"=>"username desc",
	"limit"=>"0,5",
));
```
>select,where,orderBy,limit,groupBy是参数的关键词，会执行查询拼装逻辑，所以在合并成一位数组的时候，只有这些关键词之外的键才会被理解成字段名。
>
>(例如不支持名叫limit的字段，因为函数的limit会去执行mysql的limit截取操作，这样就造成了歧义)。
>
>所以框架禁止使用关键词当做字段名，当然这也是mysql不推荐的

###onlyColumn链式函数，用来设置返回字段

默认情况下，getList会返回所有字段，在设置onlyColumn后，getList方法会只返回规定的字段，例如：

```
/*
 * 链式操作，调用完onlyColumn($arr)之后，可以继续调用getList方法。
 */
user::create()->onlyColumn('id,username')->getList(array(
	'sex'=>0
));
```
这样返回值，就只包含id和username字段

当然onlyColumn函数也可以由外部调用者调用，这才是如此设计的真正意义。

```
/*
 * 开发者定义方法，例如定义了一个getFemale方法
 */
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';
	
	//查询所有女性用户
	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}
```
上面是一个普通的开发者定义的类，有一个暴露的函数getFemale获取女性用户。下面的代码是外部使用者调用接口的代码

```
/*
 * 外部调用者调用这个方法
 */
$userHandle = new user();
$users = $userHandle->getFemale();

/*
 * 如果调用者只想取部分字段
 */
 $users = $userHandle->onlyColumn('id,username')->getFemale();
```

onlyColumn是可以通过外部传递进去的，这也是框架的真正意义。为什么设计返回字段由外部调用者决定，是以往框架的使用过程中造成的痛苦导致的反思。

>以我过去经历的框架的使用上下文，select定义的字段，由函数开发者决定，例如在最开始开发函数A的时候，返回的字段是id和username，是因为在最开始的调用者只需要这两个字段，后来又有了新的使用场景，这个使用场景需要创建时间ctime这个字段，于是开发者有两种解决办法，开发一个新的返回id, username, ctime三个字段的函数B。或者旧的函数A返回值扩充到三个字段。考虑到以后有可能出现更多场景的可能性。
>
>调用者1，我需要id,name
>
>调用者2，我需要id,name,ctime
>
>调用者3，我需要id,name,titlepic
>
>如果是第一种开发新函数的方式，每次遇到需要不同字段的使用场景，就会出现一个功能类似的函数，类永远处于未闭合的状态。给每一个使用场景独立开发函数，导致函数大量出现为独立调用者开发的函数，这些函数是和调用者需求绑定耦合的，依赖关系反转，这些函数并不具有通用性。
>
>第二种开发方式，就是返回值设置成所有需求者需要字段的并集，如果遇到上面三个调用者，函数A返回id,name,ctime,titlepic四个字段，就可以满足所有的调用者了。但是这样做有一个弊端，就是随着更多的调用者的加入，返回的字段越来越接近于全部字段(即执行mysql的语句接近于select * from table)，即使只想取一个name的调用者也需要执行select *的mysql调用，并不是按需获取查询数据库。
>
>记得之前公司的接口，有的返回值还是一个更为复杂的数组，包含一组数据和传入条件下的数据count数（count肯定也是触发了一次select count操作），然而我真的只需要那一组数据中的name字段，那个count的mysql操作就白白的浪费了一次mysql。

#####`kod_db_mysqlSingle`类`getList`方法的设计原则就是

where由开发者确定，select和limit部分由调用者指定。
groupBy处于都可以的状态

系统默认返回的是全部字段，开发者也可以指定默认的返回字段，下面会讲到。当然，会出现如下情况，虽然外部调用者只需要name字段，调用方法返回全部字段，还是只是name字段不会影响他的开发。所以加上onlyColumn对他的开发并不有益处，没法强制让他加上，但是这些事情可以通过沟通或者其他的开发规定来解决。总比之前那种解决方式好。

####外部定义获取字段的限制方式
select和limit，开发者有默认值，也可以对调用者进行一定的限制，例如不能返回密码字段。

```
/*
 * 带有select默认值的查询
 */
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';
	//查询所有女性用户
	public function getFemale(){
		return getList(array(
			'select'=>'id,name,sex,titlepic,mail',//参数带有select属性
			'sex'=>0
		));
	}
}
```
传入参数没有加select属性之前，系统默认返回全部字段，增加select了属性，就相当于这个getFemale的返回默认值就是id,name,sex,titlepic,mail这五个字段。增加了select字段还有一个作用，就是外部调用者虽然还可以通过onlyColumn来只返回部分字段，但是onlyColumn设置的字段，必须在select设置的字段中。相当于设置了外部获取的边界。

```
//下面的操作会报错，因为password不在开发者规定的select之中
user::create()->onlyColumn('id,name,password')->getFemale();

//下面的操作依旧会正常运行
user::create()->onlyColumn('id,name')->getFemale();
```

####其他select值
调用mysql的时候，select后面有时候跟的并不是字段，而是其他的查询值，例如count(*),max(id),sum(score)

`kod_db_mysqlSingle`定义了一些链式操作的函数，这些函数其实只是onlyColumn的语法糖，例如

	某个字段的平均值avg('look')
	sum 总数
	count
	max
	min
	
可以扩展外键，允许责任链

垂直分表