- 请求地址：word/xun/data?year=2018&month=10&xun=3&stationId=54557

- 响应数据

、、、
{
"number": 1,
"agvRh": 46.04999961853027,
"agvTemp": 13.910000133514405,
"sumRain": 26.00000000745058,
"minTempDay": "9月20日",
"maxTemp": 18.6,
"title": "旬报",
"maxTempDay": "9月20日",
"minTemp": 7.9
}
、、、


- 结果说明参考旬报

- 生成报告,  请求地址：word/data/build
- 请求内容

```
{
	"type":1,
	"data":{
"number": 1,
"agvRh": 46.04999961853027,
"agvTemp": 13.910000133514405,
"sumRain": 26.00000000745058,
"minTempDay": "9月20日",
"maxTemp": 18.6,
"title": "旬报",
"maxTempDay": "9月20日",
"minTemp": 7.9
	}
}
```


### 响应说明 data参考报告， type为数据类型， 1为旬报
