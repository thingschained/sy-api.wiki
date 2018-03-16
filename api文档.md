## 请求交互说明

1、请求参数：根据接口请求参数规定进行参数封装。

2、提交请求参数：将封装好的请求参数通过POST 或GET 方式提交至服务器。

3、服务器响应：服务器首先对用户请求数据进行参数安全校验，通过校验后根据业务逻辑将响应数据以JSON格式返回给用户。

4、数据处理：对服务器响应数据进行处理。

### 全局返回码说明

| 全局返回码 | 详细描述 |
| :-: | :-: |
| 0 | 请求成功 |
| 30001 | 必选参数不能为空 |
| 30002 | 数据格式错误 |
| 30003 | 用户请求过于频繁 |
| 30004 | 赋码不存在 |
| 30005 | 商品不存在 |
| 30006 | 区块对象不存在 |
| 30007 | 拆分数量错误 |
| 30008 | 赋码不是聚合码 |
| 30009 | 聚合子赋码格式错误 |
| 300010 | 聚合子赋码错误 |
| 50001 | 系统繁忙,请稍后再试 |
| 50002 | 系统维护中 |
| 50003 | 系统错误 |

## API Reference

**接口返回数据基础结构**

```
ret     : 接口返回状态码，详情见全局返回码说明
msg     : 显示状态码对应的相关信息
data    : 存放接口返回数据
```


### 物品原生赋码

**接口：** https://localhost/service/assigncode

**示例**

```
# Request
POST https://localhost/service/assigncode
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : [{
            "block_code" : "7269200581cba7e3718d215942db698ae1a6863a926153bd3434553c00c2f933c6486c582593f9baf9aae",
            "tid"    : "E564728943578239"
        }]
}
```

**返回值说明**

```
block_code  : 原生赋码
tid         : 商户系统中物品唯一标识

```

**请求参数**

|  参数           |  类型     | 是否必要   |    含义     |
| :--:             | :---:    | :--:    | :-------: |
| sn               | string   |  是     |物品条码|
| tid              | string   |  是     |商户系统中物品唯一标识|
| title            | string   |  是     |物品名称|
| alias            | string   |  否     |物品别名|
| unspsc           | string   |  否     |物品邓白氏编码|
| brand_name       | string   |  否     |品牌名称|
| sku              | string   |  是     |物品规格型号|
| longitude        | double   |  是     |经度|
| latitude         | double   |  是     |纬度|
| ext              | json     |  否     |扩展字段|


### 物品数据上报

**接口：** https://localhost/service/upload 

**示例**

```
# Request
PUT https://localhost/service/upload
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : []
}
```

**返回值说明**

> 返回操作结果，无相关业务数据返回，详情参见[返回数据基础结构](#api-reference)

**请求参数**

|  参数       |  类型   | 是否必要 |    含义     |
| :--:       | :---:   | :--:    | :-------: |
| block_code | string  |  是     | 赋码 |
| uploader   | string  |  是     |上传人|
| uploader_id| string   |  是     |上传人id|
| status     | string   |  否     |状态码|
| note       | string   |  否     |状态描述|
| longitude  | double   |  是     |经度|
| latitude   | double   |  是     |纬度|
| ext        | json     |  否     |扩展字段|


### 赋码物品打包

**接口：** https://localhost/service/package 

**示例**

```
# Request
POST https://localhost/service/package
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : {
        "block_code": "60529720afb123384310f9a3d1f17054a7820100d4915d93b07590d8c8f0da08fc6532c39c8ecd3b5d6b7"
    }
}
```

**返回值说明**

```
block_code  : 打包赋码

```

**请求参数**

|  参数        |  类型   | 是否必要 |    含义     |
| :--:       | :---:    | :--:    | :-------: |
| block_code    | string  |  否    | 填写赋码：在此赋码追加打包 为空:生成新的打包赋码 |
| sn         | string   |  否     |物品条码 （生成新的赋码需要填写）|
| tid        | string   |  否     |商户系统中物品唯一标识  （生成新的赋码需要填写）|
| title      | string   |  否     |物品名称  （生成新的赋码需要填写）|
| sku        | string   |  否     |物品规格型号  （生成新的赋码需要填写）|
| sub_code    | string    |  是     | 需要打包的赋码组(数组的json字符串)|
| uploader   | string   |  是     |上传人|
| uploader_id | string   |  是     |上传人id|
| status     | string   |  否     |状态码|
| note       | string   |  否     |状态描述|
| longitude  | double    |  是     |经度|
| latitude   | double    |  是     |纬度|
| ext        | json     |  否     |扩展字段|



### 赋码物品分包

**接口：** https://localhost/service/unpackage 

**示例**

```
# Request
POST https://localhost/service/unpackage
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" :  {
        "block_code": "60529720afb123384310f9a3d1f17054a7820100d4915d93b07590d8c8f0da08fc6532c39c8ecd3b5d6b7",
        "sub_code": [
            "7284a02c61a4e818700183476135257c707d4927e08c14277097964e63214626958c55a6bc4cda5b0a0b2",
            "723cd0c281f2e84270d8f3c4e1dbd5b3a058996280ac846520cd163be3b556e3e6e1910d3a16d87328230",
            "872c130f4516c5832e032b347e17c8559d0bb590980a46444b038f6062310c6e1565ff9a2fa8fdd0dd80f"
        ]
    }
}
```

**返回值说明**

```
block_code : 被拆包赋码
sub_code  :  拆包后的赋码

```

**请求参数**

|  参数         			  |  类型   | 是否必要  |    含义     |
| :--:         			  | :---:   | :--:     | :-------: |
| block_code   			  | string  |  是      | 需要分包的赋码|
| sub_info     			  | string   |  是      |分包结果的赋码信息(数组的json字符串) |
| sub_info[].title      | string   |  是      |分包赋码标题  |
| sub_info[].sku        | string   |  是      |分包赋码规格  |
| sub_info[].longitude  | string   |  是      |分包赋码经度  |
| sub_info[].latitude   | string   |  是      |分包赋码纬度  |
| sub_info[].tid        | string   |  是      |分包赋码商户系统中物品唯一标识  |
| sub_info[].sn        | string   |  是      |分包赋码物品条码  |
| uploader    			  | string  |  是      |上传人|
| uploader_id   			  | string |  是      |上传人id|
| note         			  | string   |  否       |状态描述|
| status       			  | string   |  否       |状态码|
| longitude  				  | double    |  是     |经度|
| latitude        		  | double    |  是     |纬度|
| ext        				  | json     |  否      |扩展字段|

### 物品流转信息查询

**接口：** https://localhost/service/tracequery 

**示例**

```
# Request
GET https://localhost/service/tracequery
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : [{
        "block_code"       : "7269200581cba7e3718d215942db698ae1a6863a926153bd3434553c00c2f933c6486c582593f9baf9aae",
        "uploader"      : "胡崔亮",
        "uploader_id"   : 1,
        "status"        : 1,
        "note"          : "商品已到达上海浦东新区",
        "ext_info"      : null,
        "latitude"      : "30",
        "longitude"     : "100",
        "type"			: 1,
        "created_at"    : "2018-03-14 11:58:22"
    },
    ....
    ]
}
```

**返回值说明**

```
block_code  : 物品赋码
uploader    : 数据上报人信息
uploader_id : 物数据上报人在商户系统中的ID
status      : 物品在商户系统的状态标识
note        : 物品当前状态的描述信息
latitude    :纬度
longitude   :经度
ext_info    : 扩展字段
type        : 类型： 1 打包  2 拆分 3 转化 4 孳息 5 位置流转
created_at  : 创建时间

```

**请求参数**

|  参数       |  类型   | 是否必要 |    含义     |
| :--:       | :---: | :--: | :-------: |
| block_code    | string |  是   |赋码|


### 物品信息查询

**接口：** https://localhost/service/codequery 

**示例**

```
# Request
GET https://localhost/service/codequery
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : {
        "sn"            : "81002711156679775444", 
        "block_code"    : "7269200581cba7e3718d215942db698ae1a6863a926153bd3434553c00c2f933c6486c582593f9baf9aae",
        "tid"           : "81002711156679775444", 
        "title"          : "流感病毒裂解疫苗",
        "alias"         : "CVL疫苗",
        "specifications": "10支/组",
        "block_hash"    : "1231i2u12giu1gghjklsada",
        "wtx_hash"      : "123125tyuiopnmas09ud0u",
        "latitude"      : "30",
        "longitude"     : "100",
        "ext_info"      : "",
        "type"			 : 0
    }
}
```


**返回值说明**

```
sn         : 物品条码
block_code : 赋码
tid        : 商户系统中物品唯一标识
title      : 物品名称
alias      : 物品别名
sku        : 物品规格
block_hash : 区块哈希
wtx_hash   : 交易hash
latitude   : 纬度
longitude  : 经度
ext_info   : 扩展信息
type 	   : 赋码类型 0：物品赋码 3：聚合 4：拆分 
```

**请求参数**

|  参数  |  类型   | 是否必要 |    含义     |
| :--: | :---: | :--: | :-------: |
| block_code | string |  是   |赋码|

### 赋码检查

**接口：** https://localhost/service/checkcode 

**示例**

```
# Request
GET https://localhost/service/checkcode
# Response
{
    "ret"  : 0,
    "msg"  : "success",
    "data" : []
}
```

**返回值说明**

> 返回操作结果，无相关业务数据返回，详情参见[返回数据基础结构](#api-reference)

**请求参数**

|  参数  |  类型   | 是否必要 |    含义     |
| :--: | :---: | :--: | :-------: |
| block_code | string |  是   |赋码|

