如果你有一张mysql表或者mongodb集合，你需要做一个后台，是否感觉又到了重复造车轮的时刻了，这时候，你需要一个快速生成后台的功能。只需要定义好字段特性，一个后台就会自动完成了。

这是一个快速通道，并不是通用的创建后台的功能，只能针对mysql单表或者mongodb单集合的增删改查，更复杂的不适用。

创建完成的后台，具有增删改查的功能。


步骤：

1、首先你得有一个Ko_Mode_Item的子类

一般情况下，每个mysql表，都会在www2011/include中有对应的Ko_Mode_Item的子类，这样我的类就可以通过这个子类的aGetList、aGet、aGetKeyField、iInsert等方法对数据进行操作。

2、接下来创建一个继承KVisa_adminApp的子类

在www2011/htdocs_admin中，创建一个浏览器可以访问到的文件，创建一个继承KVisa_adminApp的子类。

必须包含一个getDbHandle函数，返回创建的Ko_Mode_Item子类的实例


[code lang="php"]

class country extends KVisa_adminApp {

    protected function getDbHandle(){

        //例如返回一个签证模块国家列表的子类

        return new KVisa_dataBase("country");

    }

}

[/code]


3、定义表结构column
需要定义表结构，类属性column是一个数组，每一项的键名对应一个数据库字段名，每一项的值是一个数组，描述了这个字段的一些特性。 例如表字段countryMddID：


[code lang="php"]

"countryMddID"=>array(

    "title"=>"国家目的地idd",

    "notNull"=>true,

    "dataType"=>"int",

),

[/code]
可以添加的特性有：
title:字段的描述


notNull:字段是否为空


dataType:数据类型，目前有(int数字，varchar字符串，text长文字，html富文本，boolean真假值，date日期，datetime日期时间，image图片地址，file文件地址)


auto_increment:是否是自增字段（mongodb也可以使用自增长id，但是不同于mysql的自增长策略，mongodb的值为数据集的数量，例如数据集总共10条数据，当创建的时候，自增值就是11。mongodb的自增主键值可以修改）


readOnly:是否是只读字段


listShowType:在列表表格中的显示方式，hidden为隐藏


其中title、notNull、dataType是必填的


填写完所有表字段后，最终代码如下：
[code lang="php"]

class country extends KVisa_adminApp {

	protected function getDbHandle(){

		return new KVisa_dataBase('country');

	}

	protected $column = array(

		"countryMddID"=>array(

			"title"=>"国家目的地idd",

			"notNull"=>true,

            "dataType"=>"int",

        ),

        "countryName"=>array(

            "title"=>"国家名称",

            "notNull"=>true,

            "dataType"=>"varchar"

        ),

        "countryFullName"=>array(

            "title"=>"国家全称",

            "notNull"=>true,

            "dataType"=>"varchar",

        ),

        "countryEnglishMinName"=>array(

            "title"=>"国家名称的英文缩写",

            "notNull"=>false,

            "dataType"=>"varchar"

        ),

        "parentMddID"=>array(

            "title"=>"所属区域",

            "notNull"=>false,

            "dataType"=>"int"

        ),

        "isShow"=>array(

            "title"=>"是否上线",

            "notNull"=>true,

            "dataType"=>"boolean"

        ),

        "chinaEmbassy"=>array(

            "title"=>"中国驻此国家使馆描述",

            "notNull"=>false,

            "dataType"=>"html",

        ),

    );

}

[/code]
4、运行vRun() 创建一个这个类的实例，并且执行vRun函数。
[code lang="php"]

class country extends KVisa_adminApp {

	protected function getDbHandle(){

		return new KVisa_dataBase('country');

	}

	protected $column = array(

		"countryMddID"=>array(

			"title"=>"国家目的地idd",

			"notNull"=>true,

			"dataType"=>"int",

		),

		......

		......

		......

	);

}

$cgi = new country();

$cgi->vRun();

[/code]
一个简单地具有增删改查的后台就完成了
3 3


3 
更多功能扩展
1、枚举
如果某个字段的值是从某几个值中的一个，那么可以使用枚举值 使用方法是给对字段特性进行扩展dataList特性，例如下面。使用完成后，前端增删改查界面，就会使用下拉框代替输入框





[code lang="php"]

//$column中peopleType的配置如下

'peopleType'=>array(

	"title"=>"人员类型",

	"notNull"=>true,

	"dataType"=>"int",

	"dataList" =>array(

		"type"=>"Enum",

		"data"=>array(

			"1"=>"在职人员",

			"2"=>"自由职业人员",

			"3"=>"学生",

			"4"=>"退休人员",

			"5"=>"学龄前儿童",

		),

	),

),

[/code]




高级枚举，普通的枚举都是一个下拉框选择，有时候需要更复杂的枚举方式，用来方便展示



[code lang="php"]

//$column中newHeaderBg的配置如下

"newHeaderBg"=>array(

	"title"=>"子站logo",

	"notNull"=>false,

	"dataType"=>"int",

	"dataList"=>array(

		"type"=>"RichEnum",

		"data"=>$this->getNewHeaderBgImgList(),

	),

),

[/code]

[code lang="php"]

private function getNewHeaderBgImgList(){

	$allImg = KMdd_weather_config::getLogo();

	$retuanData = array();

	foreach($allImg as $k=>$v){

		$retuanData[$v] = '<img alt="" src="'.$v.'" />';

	}

	return $retuanData;//返回的是一个键值对，键是存储到数据库的数据，值是展示的html

}

[/code]
11111



2、分页控制
默认展示是一页10条，如果需要调整需要给类定义perPage属性


[code lang="php"]

class country extends KVisa_adminApp {

    protected $perPage = 20;//这样就可以把每一页显示20条

    protected function getDbHandle(){

        return new KVisa_dataBase('country');

    }

    protected $column = array(

        ......

        ......

        ......

    );

}

$cgi = new country();

$cgi->vRun();

[/code]
3、复合结构数据
有时候遇到需要向某个字段存储一组图片地址，又有时候，需要向数据库存储更为复杂的结构。 本类支持复合结构存储，就像json结构一样，每个字段的值可以是一个数组，一个对象，或者更多层的结构。 本类支持无限层级的复合结构存储。 使用mysql作为存储的时候，复合结构的字段，转成json进行存储 使用mongodb作为存储的时候，复合结构就是mongodb的bson结构进行存储 dataType定义了字段类型，例如int、varchar、data。如果需要复合机构，可以把dataType属性再往下定义array结构即可
对象型复合结构
例如表有一个content字段，这个字段需要存储一个对象，这个对象包含护照、照片。两个属性。每一个材料属性，又包含一个描述文字，和一个是否必须持有的bool值。 例如刚才这样三层复合结构，可以如下定义这个字段。



[code lang="php"]

//$column中content的配置如下

"content"=>array(

	"title"=>"需求情况",

	"notNull"=>true,

	"dataType"=>array(

		"huzhao"=>array(

			"title"=>"护照",

			"dataType"=>array(

				"text"=>array(

					"title"=>"说明",

					"dataType"=>"text",

				),

				"isneed"=>array(

					"title"=>"是否必须",

					"dataType"=>"boolean",

				),

			),

		),

		"zhaopian"=>array(

			"title"=>"照片",

			"dataType"=>array(

				"text"=>array(

					"title"=>"说明",

					"dataType"=>"text"

				),

				"isneed"=>array(

					"title"=>"是否必须",

					"dataType"=>"boolean"

				),

		),

	),

),

[/code]
5



如果需要数组类的复合结构需要套两层array



[code lang="php"]

//$column中contentJSON的配置如下

"contentJSON"=>array(

	"title"=>"申请表",

	"notNull"=>true,

	"dataType"=>array(

		array(//如果是一个数组，那么需要dataType的array里面再套一层的array即可

			"file" =>array(

				"title"=>"申请表文件",

				"notNull"=>true,

				"dataType"=>"file",

			),

			"Description"=>array(

				"title"=>"显示名称",

				"notNull"=>true,

				"dataType"=>"varchar",

			),

		)

	),

),

[/code]
6



4、自定义修改窗口样式
在复合结构层级很多的时候，有时候，insert和update的面板会比较乱，这时候，增加一些样式，方便编辑们进行浏览 字段的描述有title、notNull、dataType等描述，如果需要增加自定义样式，就需要增加css描述，例如
[code lang="php"]

//$column中countryName的配置如下

"countryName"=>array(

	"title"=>"国家名称",

	"notNull"=>true,

	"dataType"=>"varchar",

	"css"=>"background-color:green",//我给这个字符串输入框，加一个绿色的背景

),

[/code]
7


5、自定义列表某个字段展示html的内容



[code lang="php"]

//$column中supplierId的配置如下

"supplierId"=>array(

	"title"=>"灵动后台id",

	"notNull"=>true,

	"dataType"=>"int",

	"dataList"=>array(

		"type"=>"RichHtml",

		"data"=>'<a href="http://www.***.com?id={data}">灵动后台邮件{data}</a>',

	),

),

[/code]
11111



如果自定义展示的内容用到了其他的字段，甚至需要调取别的接口，或者更复杂的运算，可以采用绑定函数的方式



[code lang="php"]

//$column中mdd的配置如下

"mdd"=>array(

	"title"=>"目的地",

	"dataType"=>"int",

	"dataList"=>array(

		"type"=>"function",

		"function"=>'mddName',//通过类中的mddName函数获取展示数据

	),

),

[/code]

[code lang="php"]

//类中定义的mddName函数

protected function mddName($data){//$data传入的这条记录的数组数据

	$temp = new KMdd_infoApi();

	$mdddata = $temp->aGet($data["mdd"]);

	return Ko_Tool_Str::SConvert2UTF8($mdddata["name"])."(".$data["mdd"].")";

}

[/code]
1



6、虚拟字段
有时候需要在列表页面显示一些信息字段，但是这些信息其实没有在数据库中存储。而是取自其他的接口。方法也是通过绑定函数的方式。不过需要增加一个"noDBColumn"=>true,



[code lang="php"]

class country extends KVisa_adminApp {

	protected $perPage = 10;

	protected function getDbHandle(){

		return new KVisa_countryApi();

	}

	protected $column = array(

		/*********/

		"flagImg"=>array(

			"title"=>"国旗和跳转页",

			"noDBColumn"=>true,

			"dataList"=>array(

				"type"=>"function",

				"function"=>"flagImg",//通过调用类中的flagImg函数获取展示数据

			),

		),

		/*********/

	);

	protected function flagImg($data){//$data传入的这条记录的数组数据

		$countriMddId = $data["countryMddID"];

		return '<img width="80" src="http://images.mafengwo.net/visa/flag/flag_'.$countriMddId.'.jpg"/><br/>

			<img width="80" src="http://images.mafengwo.net/visa/flag_s/'.$countriMddId.'.jpg"/><br/>

			<a target="_blank" href="http://visa.mafengwo.cn/embassy/c-'.$countriMddId.'.html">1.国家信息</a><br/>

			<a target="_blank" href="http://visa.mafengwo.cn/embassy/zhuwai-'.$countriMddId.'.html">2.驻此国使馆</a><br/>';

	}

}

[/code]
1



7、数据默认排序方式orderBy
如果相对数据进行排序，可以给类添加orderBy属性，这个属性是一个数组型的，也就是说，可以对多个字段进行联合排序，使用方式参考下面的demo
[code lang="php"]

class weather extends KVisa_adminApp {

	protected $orderBy=array("_id"=>1);//排序方式

	protected function getDbHandle(){

		//......

	}

	//........

}

[/code]
8、唯一键
后台会自动对主键进行唯一判断。但是如果表设置了非主键的唯一键设置，则需要给类配置唯一键属性unique，属性是一个数组，数组内包含了若干个表字段，这些表字段组合值在库中唯一才可以添加。
[code lang="php"]

class weather extends KVisa_adminApp {

	protected $unique = array("name");//表中name字段是唯一键

	protected function getDbHandle(){

		//......

	}

	//........

}

[/code]
9、复杂条件搜索
默认在列表上，每个字段都增加了搜索功能，不过这个功能都只是最起初的搜索，对于字符串执行like搜索，对数字进行=搜索。

假如想要在列表增加高级搜索，可以增加listsearch属性



[code lang="php"]

//精品图库有宽度和高度两个字段，后台希望增加宽图和竖图的筛选功能，实现如下

"size"=>array(

	"title"=>"图片尺寸",

	"noDBColumn"=>true,

	"dataList"=>array(

		"type"=>"function",

		"function"=>"showImgSize",

	),

	"listsearch"=>array(

		array(

			"title"=>"宽图",

			"match"=>"width>height",

		),

		array(

			"title"=>"竖图",

			"match"=>"height>width",

		),

	),

),

[/code]

[code lang="php"]

//类的showImgSize函数

protected function showImgSize($data){

	return $data["width"]."*".$data["height"];

}

[/code]
1



有些情况下，增加搜索功能，需要一些输入值，这时候在match中增加"?"代表，要在前端增加一个输入框，事例如下



[code lang="php"]

"lastUpdateTime"=>array(

	"title"=>"最后更新时间",

	"notNull"=>false,

	"dataType"=>"date",

	"listsearch"=>array(

		array(

			"title"=>"不等于",

			"match"=>"lastUpdateTime!=?",

		),

		array(

			"title"=>"小于",

			"match"=>"lastUpdateTime<?",

		),

	),

),

[/code]