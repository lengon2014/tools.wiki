- 请求地址：word/xun/data?year=2018&month=10&xun=3&stationId=54557

- 响应数据

```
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
```

- 结果说明参考旬报

- 生成预览,  请求地址：word/preview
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


- 响应内容

```
{
    "number": 2,
    "previewUrl": "http://39.107.249.190:8000/doc/9.htm",
    "docUrl": "http://39.107.249.190:8000/doc/9.docx",
    "id": 9,
    "type": 1,
    "status": 0
}
```

- 发布， 进行word发布
- 发布接口: word/publish?id=7

- 发布的列表
- 请求接口：word/list
