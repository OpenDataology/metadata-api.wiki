## 1. 基本配置
baseUrl : [http://140.83.83.152:30900/](http://140.83.83.152:30900/)

## Module 1 : License

## 2.1 获取数据库中所有的license

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/data-license`
**请求方式：**

* GET application/json
**请求参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|pageNum|YES|int|当前在第几页|
|pageSize|YES|int|每页输出多少条记录|

**请求示例**

```plain
{
	"pageNum":2，
    "pageSize":1
}
```

**返回示例**

```plain
  {
	"totalNum":100，
    "totalPage":9，
    "data":[
    {
      "id" : 1，
      “license_name”:"MIT",
      xxxxx
      
    },{
      "id" : 2，
      “license_name”:"CC BY-SA 4.0",
      xxxxx
    }
    ]
  }
 
```
## 2.2 通过id获取数据库中license基本信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_license_basic_by_id`
**请求方式：**

* GET application/json
**请求参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|id|YES|int|id|

**请求示例**

```plain
{
	"id":2
}
```

**返回示例**

```plain
 {
    "data": {
        "id": 1,
        "license_name": "MIT License",
        "license_type": "License",
        "osi_approved": "Yes",
        "short_identifier": "MIT"
    },
    "status": "success"
}
 
```
## 2.3 通过name获取数据库中license基本信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_license_basic_by_name`
**请求方式：**

* GET application/json
**请求参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|name|YES|int|license名称|

**请求示例**

```plain
{
	"name":"MIT License"
}
```

**返回示例**

```plain
 {
    "data": {
        "id": 1,
        "license_name": "MIT License",
        "license_type": "License",
        "osi_approved": "Yes",
        "short_identifier": "MIT"
    },
    "status": "success"
}
 
```

## 2.4 通过id获取某一个license下的data分类所有属性数据

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_license_data_by_id`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|id|YES|int|license_id|

**请求示例**

```plain
{
	"id":1
}
```

**返回示例**

```plain
  {
    "can":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "cannot":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "obligation":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "limitation":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
  }
 
```

## 

## 2.5 通过id获取某一个license下的model分类所有属性数据

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_license_model_by_id`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|id|YES|int|license_id|

**请求示例**

```plain
{
	"id":1
}
```

**返回示例**

```plain
  {
    "can":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "cannot":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "obligation":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
    "limitation":[
    {
      "id" : 1，
      “property”:"Access",
      "chinese":"许可进入"
    },{
      "id" : 2，
      “property”:"Modification",
      "chinese":"许可修改"
    }
    ]
  }
 
```

## 2.6 通过id获取某一个license下的other分类所有属性数据

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_license_other_by_id`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|id|YES|int|license_id|

**请求示例**

```plain
{
	"id":1
}
```

**返回示例**

```plain
  {
    "data":[
    {
      "id" : 1，
      “property”:"Credit",
      "chinese":"署名"
      "value":xxxxxx
    }
    {
      "id" : 2，
      “property”:"license_validity",
      "chinese":"许可时限"
      "value":xxxxxx
    }
    {
      "id" : 3，
      “property”:"Credit",
      "chinese":"署名"
      "value":xxxxxx
    }
    {
      "id" : 4，
      “property”:"Credit",
      "chinese":"署名"
      "value":xxxxxx
    }
    ]
  }
 
```

## 2.7 增加license信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/add_datalicense`
[请](http://http://140.83.83.152:30900/api/v1/get_dataset)[求](http://http://140.83.83.152:30900/api/v1/get_dataset_)**方式：**

* POST application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|data|YES|json|dataset_name|

**请求示例**

```plain
 "data":{
 [{  
      “license_name”:"FFHQ",
      "license_type":"MIT"
      "short_identifier":xxxxxx
      xxxxxx
  },
  {  
      “license_name”:"FFHQ",
      "license_type":"MIT"
      "short_identifier":xxxxxx
      xxxxxx
  }]
}
```

**返回示例**

```plain
  {
    "affectedRow":"20",
    "result":"success",
     "data":{
      “license_name”:"FFHQ",
      "license_type":"MIT"
      "short_identifier":xxxxxx
      xxxxxx
  }
  }
 
```

## Module 2 : Dataset

## 3.1 获取数据库中所有的dataset

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/dataset`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|pageNum|YES|int|当前在第几页|
|pageSize|YES|int|每页输出多少条记录|

**请求示例**

```plain
{
	"pageNum":2，
    "pageSize":1
}
```

**返回示例**

```plain
  {
	"totalNum":100
    "totalPage":9
    "data":[
    {
      "id" : 1，
      “dataset_name”:"FFHQ",
      xxxxx
      
    },{
      "id" : 2，
      “dataset_name”:"cityscape",
      xxxxx
    }
    ]
  }
 
```
##   

## 
## 3.2 通过id获取dataset信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_dataset_by_id`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|id|YES|int|dataset_id|

**请求示例**

```plain
{
	"id":1
}
```

**返回示例**

```plain
  {
    "data":[
    {
      "id" : 1，
      “dataset_name”:"FFHQ",
      "dataset_license":"MIT"
      "dataset_license_from":xxxxxx
      xxxxxx
    }
  }
 
```

## 3.3 通过dataset_name获取dataset信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/get_dataset_by_name`
**请求方式：**

* GET application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|name|YES|text|dataset_name|

**请求示例**

```plain
{
	"name":"FFHQ"
}
```

**返回示例**

```plain
  {
    "data":[
    {
      "id" : 1，
      “dataset_name”:"FFHQ",
      "dataset_license":"MIT"
      "dataset_license_from":xxxxxx
      xxxxxx
    }
  }
  }
 
```

## 3.4 增加dataset信息

**请求URL：** 

* `http://http://140.83.83.152:30900/api/v1/add_dataset`
[请](http://http://140.83.83.152:30900/api/v1/get_dataset)[求](http://http://140.83.83.152:30900/api/v1/get_dataset_)**方式：**

* POST application/json
**参数：**

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|data|YES|json|dataset_name|

**请求示例**

```plain
 "data":{
 [{  
      “dataset_name”:"FFHQ",
      "dataset_license":"MIT"
      "dataset_license_from":xxxxxx
      xxxxxx
  },
  {  
      “dataset_name”:"FFHQ",
      "dataset_license":"MIT"
      "dataset_license_from":xxxxxx
      xxxxxx
  }]
}
```

**返回示例**

```plain
  {
    "affectedRow":"20",
    "result":"success",
     "data":{
      “dataset_name”:"FFHQ",
      "dataset_license":"MIT"
      "dataset_license_from":xxxxxx
      xxxxxx
  }
  }
 
```

 

**简要描述：** 

* 获取数据库中所有的license
* 发Get请求获取数据库中12条dataset数据（首页dataset展示）
* 发Get请求到后端接口返回**For data (Stand alone)**下6条属性数据（license详细信息页）（Modification、Represent、Network use is distribution、Distribute、Tagging、Access）
* 发Get请求到后端接口返回**For data in conjunction with models**下9条属性数据（license详细信息页）（Benchmark、Research、Publish、Distribute、Tagging、Internal use、Output commercialization、Model commercialization、Model reverse engineer）
* 发Get请求到后端接口返回**others**下5条属性数据（license详细信息页）（Credit/Attribution notice、License Validity period、Liability/Warranty、Designated Third Parties、Additional conditionsr）
* 发Get请求到后端接口返回**daset全部属性**（dataset详细信息页）
**请求URL：** 

* `http://xx.com/api/dataCache/pushGiteeIssue`
**请求方式：**

* POST application/json
**参数：** 

|参数名|必选|类型|说明|
|:----|:----|:----|:----|
|issueID|YES|string|issue在Gitee中的编码，通常是是6位字符加数字编码|
|issueAction|YES|string|issue事件类型，“open”,“state_change,"collaborate", "uncollaborate","assign","unassign"|
|issueUser|YES|object|issue提出人昵称|
|issueTime|YES|string|issue提出时间|
|issueType|YES|string|issue类型|
|issueUpdateTime|条件可选|string|issue更新时间|
|issueAssignee|条件可选|string|issue答复人|
|issueLabel|条件可选|JSOStirng|issue标签|
|issueTitle|issueTitle|string|issue标题|
|issueContent|条件可选|string|issue正文|

**请求示例**

```plain
{
	"issueID":"issueIDabc123",
	"issueAction":"issueAction：Create、Del...",
	"issueUser": {
      "issueUserID"："issueUserIDabc123"，
      "issueUserName"："mfl",
      "isEntUser":0,
      "isOrgUser":0
    },
	"issueTime":"RFC3399",
    "issueType":"Bug-Report"
	"issueUpdateTime":"RFC3399",
	"issueAssignee":"用户ID？"，
    "issueLabel":
    [
      {
        "labelName" : "SIG/XXX",
        "labelDesciption" : "Hello, World1"
      }
      {
        "labelName" : "Comp/XXX",
        "labelDesciption" : "Hello, World2"
      }
    ]
}
```

**返回示例**

```plain
  push成功 204
  push失败 505
  push不能解析 405
  返回body 根据错误编码再进行详细说明(后续再说)
 
```
**返回参数说明** 
|参数名|类型|说明|
|:----|:----|:----|

**备注** 

* 更多返回错误代码请看首页的错误代码描述

