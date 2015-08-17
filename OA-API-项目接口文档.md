###所有访问链接均需要带有签名（sign），时间戳（timestamp: unix 时间戳），请求客户端（client）

####签名算法：

* 首先项目需要配置 token 
* 把除了sign以外的所有请求的参数转换成 "key=value" 这样的字符串， 例如 {order_id: 33}转换为"order_id=33"
* 把所有的参数字符串进行字母顺序排列，并且用 & 符号链接
* 把 请求的path+?+上面得到的参数字符串+token进行md5混淆并转为小写
* 把混淆的结果作为sign参数的值一起传过来

例如：假设token 为1122， 并发起这样一个 post 请求：

    http://oa_support.edaixi.com/api/v1/messages/send

参数：

    {
      "courier_id":"22",
      "msg_content":"content",
      "msg_title":"title",
      "msg_type":"ticket",
      "timestamp":"1430142694",
      "client":"oa"
    }

那么计算出的参数字符串结果为：

    "client=oa&courier_id=22&msg_content=content&msg_title=title&msg_type=ticket&timestamp=1430142694"

md5加密的整个字符串为

    "/api/v1/messages/send? client=oa&courier_id=22&msg_content=content&msg_title=title&msg_type=ticket&timestamp=14301426941122"

签名结果为

    faf896503a5db333d2d0065491818a01

注意后面的  1122  是本地存储的token

最终请求的参数应为

    http://oa_support.edaixi.com/api/v1/messages/send

参数：

    {
      "courier_id":"22",
      "msg_content":"content",
      "msg_title":"title",
      "msg_type":"ticket",
      "timestamp":"1430142694",
      "client":"oa"，
      "sign":"faf896503a5db333d2d0065491818a01"
    }

###接口返回类型：

分为成功和失败：

####成功：

    {
      "ret": true,
      "data": {
        "courier_id": "22",
    }}

####失败：
    {"ret": false,
      "error_msg": {
      "user not found"
    }}

###人员接口：
分为创建接口，更新接口，禁用以及重新启用接口

####创建接口:

    post /api/v1/users/create_user

参数：

    requires :name, type:String
    requires :email, type:String
    requires :login, type:String       （登录名）
    requires :department, type:String  （部门）
    requires :tel, type:String
    requires :password, type:String
    requires :position, type:String    （职级）
    requires :cities, type:String      （负责城市）

####更新接口：

  post /api/v1/users/id/从接口返回的id/update

参数：

    optional :name, type:String
    requires :id, type:String
    optional :email, type:String
    optional :login, type:String
    optional :department, type:String
    optional :tel, type:String
    optional :password, type:String

####禁用接口：

    post /api/v1/users/id/从接口返回的id/close

####重新启用接口：

    post /api/v1/users/id/从接口返回的id/reopen


####消息接口：

    post /api/v1/messages/send

参数：

    requires :courier_id, type:String
    requires :msg_content, type:String
    requires :msg_title, type:String
    requires :msg_url, type:String
    requires :msg_type, type:String

其中

  工单消息 msg_type 为 oa_ticket
  支付消息 msg_type 为 oa_payment

####快递员信息获取接口

    get /api/v1/couriers/get_by_id

参数：

    requires :id, type:String

###订单信息接口

####id 获取订单：

    get /api/v1/orders/get_by_id

参数：

    requires :id, type:String

####order_sn获取订单：

    get /api/v1/orders/get_by_order_sn

参数：

    requires :order_sn, type:String


####订单接口返回值：

    :id,
    :city  城市
    :category 品类
    :tel 用户电话
    :username 订单用户姓名
    :status_delivery, （订单状态）
    :jiagongdian_id,  （加工店id）
    :jiagongdian,      (加工店名称)
    :courier_qu_id,      （取件快递员id）
    :courier_qu,      （取件快递员）
    :courier_song,    （送件快递员）
    :courier_song_id,    （送件快递员id）
    :zhandian_id,     (服务站点id)
    :zhandian,     (服务站点名称)
    :xiaoe_yizhan_id,     (小e驿站id)
    :xiaoe_yizhan,     (小e驿站名称)
    :pay_status,      （支付状态）
    :ordersn, (订单号)
    :url               (订单展示原始链接，需要配合其他参数才能访问)
    :remark 备注
    :is_fanxidan 是否是返洗单()
    （is_fanxidan == ture 以下参数返洗单才有）
    :original_id (原定单id)
    :original_city
    :original_ordersn 原订单号
    :original_category_id
    :original_category
    :original_jiagongdian_id
    :original_jiagongdian
    :original_url
###订单展示链接：

### 部门接口

#### 创建部门

    post /api/v1/departments

参数：

    requires :title （名称）
    requires :tel （电话）
    requires :city （城市）
    requires :area （区域）
    requires :address （地址）
    requires :is_show （是否显示）
    optional :department_id （部门类型id）
    optional :mobile （备用电话）
    optional :lat （经度）
    optional :lng （纬度）
    optional :usertel （负责人电话）
    optional :total （产能）

其中部门类型id和城市需要从其他接口获得,department_id不传，不会写入数据库

#### 更新部门

    post /api/v1/departments/update

参数：

    requires :id (返回的id)
    optional :title
    optional :tel
    optional :city
    optional :area
    optional :address
    optional :is_show
    optional :department_id
    optional :mobile
    optional :lat
    optional :lng
    optional :usertel
    optional :total
    optional :outlet_type

### 部门类型

#### 创建部门类型

    post /api/v1/prefixes

参数：

    requires: name (名称)
    requires: prefix （部门类型缩写）
    requires: city_name (城市名称（例如：北京）)

#### 查询部门类型（id）

    get /api/v1/prefixes/get_by_id

参数：
    requires: id

返回值：

    {
    "ret": true,
    "data": [
        {
        "id": 1,
        "name": "部门类型",
        "prefix": "ASW",
        "city_id": 1
        }
      ]
    }

#### 查询部门类型（name）

    get /api/v1/prefixes/by_city_and_name

参数：
    requires: name
    requires: city_id

返回值同使用id查询


### 获取城市列表
 
  get /api/v1/cities/get_all

参数: 正常的签名参数
返回值：


从订单接口获取到的url基础上，需要加入 timestamp， 访问人的 worker_id, client 以及签名才能正常访问，签名算法同前


    
    {
      "ret": true,
      "data": [
        {
          "id": 1,
          "name": "北京",
          "is_show": true,
          "zip_code": "0010"
        },
        {
          "id": 2,
          "name": "上海",
          "is_show": true,
          "zip_code": "0021"
        },
        {
          "id": 3,
          "name": "深圳",
          "is_show": true,
          "zip_code": "0755"
        }