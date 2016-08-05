$page = webObjectbase::create();
$params = kod_web_httpObject::getFuncNameAndParams();
$params['id'] = intval($params['id']);

$page->article = liuxueArticle::create()->foreignData('classid','classid,featherclass,classpath,classname')->getByKey($params->id);
if(!empty($page->article)){
	$page->hotSchool = liuxueArticle::create()->getHotSchool($page->article['classid']['classid'],8);
	$parentClassId = phomeEnewsClass::create()->onlyColumn('bclassid')->getByKey($page->article['classid']['classid']);
	$allBrotherClass = phomeEnewsClass::create()->getChildClass($parentClassId['bclassid']);
	$allBrotherClass = kod_tool_array::getNewArrOfArrColumn($allBrotherClass,'classid');
	$page->otherArticleOfType = liuxueNews::create()->getHotArticle(284,6);
	$page->otherCountryNews = liuxueNews::create()->getHotArticle($allBrotherClass,8);

	$page->featherClassInfo = phomeEnewsClass::create()
			->onlyColumn('classid,classpath,classname')
			->getByKeys($page->article['classid']['featherclass']);
	$page->featherClassInfo[] = array(
		'classid'=>$article['classid']['classid'],
		'classname'=>$article['classid']['classname'],
		'classpath'=>$article['classid']['classpath'],
	)
	$page->fetch('articleSchool.tpl');
}