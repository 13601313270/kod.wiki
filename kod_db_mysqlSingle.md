#简介
`kod_db_mysqlSingle`是操作数据库最常用的类，通过方便的接口封装避免调用者编写sql语句。

#初始化


首先你得有一张mysql的表，下面例子中我们有了一张名叫`baiduBack`的表。定义一个继承`kod_db_mysqlSingle`的子类。然后定义`tableName`、`key`、`keyDataType`三个属性，分别代表表名，主键字段和主键类型。
> 三个属性推荐使用`protected `类型的

```
class baiduBack extends kod_db_mysqlSingle{
	protected $tableName = 'baiduBack';
	protected $key = 'keyWord';
	protected $keyDataType = 'varchar';
} 
```

这样就拥有了一个操作数据库`baiduBack`表的类了

#常用的函数

操作              |	作用                   | 类型          |
-----------------|------------------------|---------------|
getByKey         |通过主键的值，获取一条记录   | public       |
getByKeys        |通过一组主键的值，获取一组记录| public       |
getList          |按条件返回一次select查询结果| protected    |
insert           |插入一条记录			      | protected    |
update           |修改记录			         | protected    |
deleteById       |删除一条记录			      | protected    |
deleteByIds      |删除若干条记录			      | protected    |
delete           |根据条件删除所有记录        | protected    |

##权限限制
除了`getByKey`方法，其余的方法都是**protected**类型的，这么做是处于安全保证，不允许外部直接调用，一旦外部调用了错误的delete，也许会造成整个数据库清除。所以必须由业务工程师封装相应的public类型的命令，可控的放开一部分操作，并对操作进行限制。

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

具体的update和insert命令后面会详细讲解，此处只是事例一下如何可控的暴露方法。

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
//数据库中字段username的值是wanghaoran，并且password是*****的数据
getList(array(
	"username"=>"wanghaoran",
	"password"=>"*****",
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
//放到where中，此处代表date大于2016-06-13的数据
getList(array(
	'where'=>'date>"2016-06-13"',
));
```
多个条件的时候

```
//如果多个条件，自动把where改成一个数组，并放入多个条件字符串即可
getList(array(
	'where'=>array(
		'date>"2016-06-13"',
		'name like "%wang%"',
	)
));
```
#####5、设置orderBy或者limit条件的时候
######5.1where可以存放更为复杂的筛选条件
```
getList(array(
	'where'=>array(
		'date>"2016-06-13"',
		'name like "%wang%"',
	)
	"orderBy"=>"username desc",
	'limit'=>100,
));
```
######5.2where也可以存放着键值对筛选条件
```
$result = $userHandle->getList(array(
	"where"=>array(
		"username"=>"wanghaoran",
		"password"=>"*****",
	),
	"orderBy"=>"username desc",
	'limit'=>100,
));
```
######5.3也可以把键值对型筛选条件从where中提取出来，化为一维数组(username和password)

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
>所以框架禁止使用关键词当做字段名，如果情况真的推荐，也不用担心，可以使用此例子前一个5.1或者5.2的通过数组where属性方式。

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
	

###可以扩展外键
在过去的经验中，想要查找完整的数据，总是要调取很多接口，比如在使用场景中，我需要知道**用户名称**和**用户所在城市名称**。以往的情况下，我需要通过用户接口获取**用户名称**和用户**所在城市id**,再通过城市id，通过城市接口去取出城市的信息。这个过程往往牵扯到更多的人人之间的交互。

在kod框架的设计思想中，比起调用者而言，直接相关接口间的了解程度是更高的。本例中，比起调用者，用户接口的开发人员更了解城市接口。因为有字段的逻辑的耦合。所以讲这部分调用，通过直接接口传到进行。用户接口的开发人员定义好自己的某个字段的扩展关系。

如果没有自动外键调用，调用方法就如下所示

```
//还是以用户表举例
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';

	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}

//另一个部门程序开发的城市类
class city extends kod_db_mysqlSingle{
	protected $tableName = 'city';
	protected $key = 'id';
	protected $keyDataType = 'int';
}

//使用者，如果想获取需求，需要这样写
$userList = user::create()->onlyColumn('id,name,cityid')->getFemale();

//汇总所有的cityid
$cityIds = kod_tool_array::getNewArrOfArrColumn($userList,'cityid');

//根据id查询所有城市名称
$citys = city::create()->getByKeys($cityIds);
$citys = kod_tool_array::groupByColumn($citys,'id');

//然后再根据使用需要去组合这两组数据使用
```
这样使用会造成额外的操作，使调用者得了解更多的提供者。当然user开发者可以在getFemale方法中自动去获取城市信息，但是请回想一下刚才说的onlyColumn小结的反面教材，这样做同样会造成之前提到的没有按需获取，不同的应用场景不要不同的扩展，这样做比之前没有加onlyColumn带来的代价更大的查询代价。

下面将要介绍`kod_db_mysqlSingle`类的一个重要功能，调用方外键调用委托给直接相关类。操作很简单。以刚才的情况举例`user`表的cityid字段，存储的是`city`表的一条记录。那么开发者需要在内部增加`$foreignKey`字段配置。

```
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';

	/*
	 * 外键的配置都在$foreignKey变量中设置
	 * 本表的cityid对应的数据应该从city类中获取
	 */
	protected $foreignKey = array(
		'cityid'=>'city'
	);

	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}
```
foreignKey存放的是一个键值对的数组，键就是本表的字段名，值就是一个字符串，这个字符串其实是另一个kod_db_mysqlSingle子类的类名，就是刚才定义的city类。这句的含义就是：本表的cityid是一个外键，对应的数据需要从city类获取。

```
protected $foreignKey = array(
    'cityid'=>'city'
);
```

如果有多个外键，只需要一一添加到foreignKey数组中即可。

声明完外键字段和对应的kod_db_mysqlSingle子类映射关系后，即完成了所有操作，开发者无需额外的开发工作，符合声明式编程的思想。真的就这么简单。

本类的开发者，只是定义了映射关系，至于某次查询是否同时返回外键的值，完全由外部调用者决定。


还记得刚才的调用者的例子么？

```
$userList = user::create()->onlyColumn('id,name,cityid')->getFemale();

//汇总所有的cityid
$cityIds = kod_tool_array::getNewArrOfArrColumn($userList,'cityid');

//根据id查询所有城市名称
$citys = city::create()->getByKeys($cityIds);
$citys = kod_tool_array::groupByColumn($citys,'id');
```

使用foreignKey操作就可以简化为一行
```
$userList = user::create()->foreignData('cityid')->onlyColumn('id,name,cityid')->getFemale();
```

<table>
	<tr>
		<td>没有加foreignData('cityid')返回值</td>
		<td>增加foreignData('cityid')的返回值</td>
	</tr>
	<tr>
		<td>
			array(<br/>
				&nbsp;&nbsp;&nbsp;&nbsp;array(<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id=>1<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name=>张三<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>cityid=>110</b><br/>
				&nbsp;&nbsp;&nbsp;&nbsp;)<br/>
								&nbsp;&nbsp;&nbsp;&nbsp;array(<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id=>2<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name=>赵四<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>cityid=>120</b><br/>
				&nbsp;&nbsp;&nbsp;&nbsp;)<br/>
			)
		</td>
		<td>
			array(<br/>
				&nbsp;&nbsp;&nbsp;&nbsp;array(<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id=>1<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name=>张三<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>cityid=>array(</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>id=>110</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>name=>北京</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>score=>94</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>)</b><br/>
				&nbsp;&nbsp;&nbsp;&nbsp;)<br/>
								&nbsp;&nbsp;&nbsp;&nbsp;array(<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id=>2<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name=>赵四<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>cityid=>array(<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>id=>120</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>name=>上海</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>score=>98</b><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)</b><br/>
				&nbsp;&nbsp;&nbsp;&nbsp;)<br/>
			)
		</td>
	</tr>
</table>

增加了`->foreignData('cityid')`之后，cityid会自动从一个值110转变为一个详细的数组。默认返回城市表的所有字段，如果只需要部分字段，foreignData第二个字段就可以指定。`->foreignData('cityid','id,name')`，扩展外键的值只有id和name连个字段。

>设计的意义在于，相关的类之间的了解程度要优于外部调用者，通过相关类之间指定外键，让外部调用者需要了解的知识处于最少的水平，甚至调用者根本不知道有一个city类的存在。而且这么调用这的很爽。
>
>kod框架的设计风格倾向于链式操作，这样所有的代码阅读起来更像是读一个句子。所有的调用者的代码读起来更像是**做什么**，而非**怎么做**。

再次读一下刚才调用**句子**，美感十足，甚至外行人都能翻译这句话的含义

```
//操作一下用户表    我需要id,name,cityid数据      帮我把city信息填充一下    就是这些要求，帮我差一下女性数据呗。
user::create()->onlyColumn('id,name,cityid')->foreignData('cityid')->getFemale();
```



###垂直分表
垂直分表是把数据库部分字段存储在另一张表的设计方式，在过去的方式中，查询起来非常不方便。需要加大量的判断。在kod_db_mysqlSingle中，通过简单的配置即可完成操作。甚至在调用方看开只是一张普通的表。

例如之前的用户表对应的user类

```
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';
	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}
```

现在给用户表扩充了一张水平分表用来存储个人简历信息(一般而言把这种大段正文信息建立一个垂直分表是一种常用的做法)。字段有

表名user_resume

字段              |	类型                   | 作用          |
-----------------|------------------------|---------------|
id               | id                     | 主键id        |
resumecontent    | text                   | 正文          |


又扩充了用户金币账户表user_coin

字段              |	类型                   | 作用          |
-----------------|------------------------|---------------|
id               | id                     | 主键id        |
moneyCount       | int                    | 金币积分       |
userLevel        | int                    | 用户等级       |


以往得通过多次查询进行获取，现在可以通过简单地配置`verticalTable`属性就可以搞定

```
class user extends kod_db_mysqlSingle{
	protected $tableName = 'user';
	protected $key = 'id';
	protected $keyDataType = 'int';
	
	//要扩充的垂直分表字段都存储在verticalTable变量中
	protected $verticalTable = array(
		'resumecontent'=>'user_resume',
		'moneyCount'=>'user_coin',
		'userLevel'=>'user_coin',
	);
	
	public function getFemale(){
		return getList(array(
			'sex'=>0
		));
	}
}
```

前面的键就是字段名，值就是字段所在的垂直表表名

```
protected $verticalTable = array(
	'resumecontent'=>'user_resume',
	'moneyCount'=>'user_coin',
	'userLevel'=>'user_coin',
);
```
	
这样就可以在user类的操作中尽情的使用这些字段了。增删改查操作都可以，就仿佛这些字段本身就在一张表里。目前不支持垂直分表字段重名的处理。