

## 1、上传文件


## URL


    /api/articles/

## 请求参数
---
| 字段 | 类型 | 是否必选 | 可为空 | 默认值 | 说明 | 示例
| ---- | ---- |  ---- |  ---- | ---- | ---- | ----
| title | string | Y | N |  |文章标题| |
| url | string | Y | N |  | URL| |
| article_set_id | int | Y | N | |目录id | |

## 请求body
---

```
{
	"title": "erjiceping4",
	"url": "http://www.geekpark.net/news/223538",
	"article_set_id": 1
}
```

## 返回结果
---
```
{
    "id": 7,
    "title": "erjiceping5",
    "url": "http://www.geekpark.net/news/223538",
    "created_by": {
        "id": 1,
        "nickname": "haojinming"
    },
    "created_at": "2018-04-07T10:33:02.423903+08:00",
    "updated_at": "2018-04-07T10:33:02.423864+08:00",
    "collection_id": 7
}
```

## 2、新建目录

## URL
---

    /api/folders/

## 请求参数
---
| 字段 | 类型 | 是否必选 | 可为空 | 默认值 | 说明 | 示例
| ---- | ---- |  ---- |  ---- | ---- | ---- | ----
| name | string | Y | N |  |目录名| |
| is_private | bool | Y | N |  |是否私密| |


## 请求body
---

```
{
	"name": "test3",
	"is_private": false
}
```

## 返回结果
---
```
{
    "id": 4,
    "name": "test3",
    "is_private": false,
    "created_at": "2018-04-06T01:57:10.428704Z",
    "updated_at": "2018-04-06T01:57:10.428659Z"
}
```

## 3、修改目录

## URL
---

    /api/folders/<article_set_id>

## 请求参数
---
| 字段示例 | 类型 | 是否必选 | 可为空 | 默认值 | 说明 | 
| --- | ---- |  ---- |  ---- | ---- | ---- | ----
| article_set_id  | int | Y | N |  |目录id（folder的id）| |
| name | string | Y | N |  |目录名| |
| is_private | bool | Y | N |  |是否私密| |



## 请求body
---

```
{
	"name": "test3",
	"is_private": false
}
```

## 返回结果
---
```
{
    "id": 4,
    "name": "test3",
    "is_private": false,
    "created_at": "2018-04-06T01:57:10.428704Z",
    "updated_at": "2018-04-06T01:57:10.428659Z"
}
```

