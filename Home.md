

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

