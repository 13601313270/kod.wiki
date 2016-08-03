
`class baiduBack extends kod_db_mysqlSingle{
	protected $tableName = 'baiduBack';
	protected $key = 'keyWord';
	protected $keyDataType = 'varchar';
}`


总的原则
where由开发者确定，select和limit部分由调用者指定。
select和limit，开发者有默认值，也可以对调用者进行一定的限制，例如不能返回密码字段的值。

select有一些语法糖
某个字段的平均值avg('look')
sum
总数count
groupBy
max
min
可以扩展外键，允许责任链

垂直分表