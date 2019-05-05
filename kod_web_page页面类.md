
`kod_web_page`是kod框架的页面类，用来页面输出，内部使用的是smarty模板引擎
下面我们一个demo


```
/*  php文件  */
 
//接收网址参数
$title =$_GET['title'];

//创建一个网页对象
$page = new kod_web_page();

//赋值title和cityList变量
$page->title = $title;
$page->cityList = array('北京','天津');

//以test.tpl为模板输出
$page->fetch('test.tpl');
```

下面的这个就是test.tpl模板文件

```
<!doctype html>
<html>
<head>
	<title>{$title}</title>
</head>
<body>
	{foreach $list as $v}
		<p>{$v}</p>
	{/foreach}
</body>
</html>
```

运行后的结果

```
<!doctype html>
<html>
<head>
	<title>这个是标题</title>
</head>
<body>
			<p>北京</p>
			<p>天津</p>
	</body>
</html>
```

这是一个典型的控制器和view层分离的代码。但是整个框架其实是不推荐使用mvc架构的。更倾向于使用视图驱动的策略，所以推荐把`kod_web_page`执行的逻辑做的尽可能的薄。其余的逻辑，用展示层来拉取。

默认的`kod_web_page`只是执行了简单的逻辑，如果你想加一些通用的逻辑，例如所有后台都需要执行登录验证判断，那你就得自己去定义一个`kod_web_page`的子类。然后去复写一些方法。

要复写部分方法，增加额外通用功能，就要先了解一下页面对象的生命周期。


1、初始化页面对象

2、给页面对象赋值(使用方最主要的业务部分)

3、初始化smarty

4、运行smarty的tpl模板生成php缓存文件

5、运行php缓存文件，生成html



在任何两步之间，`kod_web_page`都添加了额外的函数锚点，允许对上一步的操作进行额外的加工、判断、统计等等。


### 业务前置层
介于

1、初始化页面对象

2、给页面对象赋值(使用方最主要的业务部分)

之间这两部之间执行，例如后台页面，创建完对象(new对象)之后，需要加上登录验证，这时候就可以把登录验证的逻辑放到业务前置层。所有使用后台页面对象的使用者都会在这初始化之后，自动执行这部分逻辑。重写一下preRun函数即可

```
//创建一个继承自kod_web_page的后台页面对象
class adminPage extends kod_web_page{
	//preRun函数执行在对象创建之后
	public static function beforeRun(){
		if($_COOKIE['token']==''){
			header("Location:*****");exit;
		}
	}
}

//对于使用方来讲，调用和普通的kod_web_page是一样的
$id = intval($_GET['id']);
$page = new adminPage();
$page->title = '这个是标题';
$page->list = array('北京','天津');
$page->fetch('test.tpl');
```

如果遇到了cookie为空的情况，会自动跳转到其他地址，这就是业务前置层

### 业务后置层

业务后置层是在这两步骤之间执行

2、给页面对象赋值(使用方最主要的业务部分)

3、初始化smarty

也就是执行页面对象的`fetch`函数之前执行，通过设置`beforeFetch`函数的方式执行，经常用于变量检查、通用变量输出。
例如有一个变量，在所有后台页面中都需要输出到前端，如果每个页面都手动添加这个属性，非常不方便，而且容易遗忘，这时候就可以在beforeFetch中添加。


```
//创建一个继承自kod_web_page的后台页面对象
class adminPage extends kod_web_page{
	//preRun函数执行在对象创建之后
	public function beforeFetch(){
		//统一输出用户信息变量
		$this->userInfo = user::get($_GET['id']);
	}
}

//对于使用方来讲，调用和普通的kod_web_page是一样的
$id = intval($_GET['id']);
$page = new adminPage();
$page->title = '这个是标题';
$page->list = array('北京','天津');
$page->fetch('test.tpl');

```

### 模板处理层
其实就是smarty的前置过滤器
绑定

```
public static function machiningTemplate($tpl_source, Smarty_Internal_Template $template){
	return $tpl_source;
}
```
	
### php处理层
```
public static function machiningPHP($phoCode, Smarty_Internal_Template $template){
	return $phoCode;
}
```

### html处理层
```
public static function machiningHtml($htmlCode, Smarty_Internal_Template $template){
	return $htmlCode;
}
```