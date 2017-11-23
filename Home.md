# PHP SDK 使用说明

欢迎使用SMN服务PHP SDK。SMN服务PHP SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何使用PHP SDK 并开始调用。

# 环境准备

* 1、PHP SDK 适用于PHP 5.5及以上版本。
* 2、您需要一个华为云账号。

# SDK 获取和安装

##  获取 PHP SDK
* SMN 服务的PHP SDK 可以在本项目里获取:[PHP SDK下载地址](https://github.com/SimpleMessageNotification/smn-sdk-php/archive/master.zip)  <br/>

## 引入PHP SDK

* 解压smn-sdk-php-master.zip文件，将smn-sdk-php目录copy到工程里面。
* 在调用文件中引用smn-sdk-php/Bootstrap.php，例如：require_once(__DIR__ . '/../smn-sdk-php/Bootstrap.php');。
* 导入SMN的命名空间。

# 开始使用

以下这个代码示例向您展示了调用SMN服务PHP SDK 的 3 个主要步骤：

* 创建云租户账户对象

* 设置SMN请求对象和构建要发送的请求对象

* 发送请求并处理

## 发送短信样例
```
       //引用smn-sdk-php初始化文件
       require_once(__DIR__ . '/../smn-sdk-php/Bootstrap.php');

       //导入SMN的命名空间
       use SMN\Auth\CloudAccount as CloudAccount;
       use SMN\Core\RestClient as RestClient;
       use SMN\Request;

       // 以用户名、密码、DomainName、访问的区域实例化 云租户对象
       //userName:'useX',password:'abc123',domainName:'useX',regionId:'cn-south-1'
       $account = new CloudAccount('useX','abc123','useX','cn-north-1');
       //用创建好的云租户对象 实例化发送短信的 请求体对象
       $smsRequest = new Request\SmsPublishRequest($account);

       // 设置手机号码 号码格式 (+)(国家码)(手机号码)
       $smsRequest->setEndpoint("+86153******50");
       // 设置短信内容
       $smsRequest->setMessage("测试短信验证码12345");
       // 设置短信签名
       $smsRequest->setSignId("6be340e91e5241e4b5d85837e6708310");
       // 构造要发送的请求对象
       $request = $smsRequest->buildRequest();
       // 发送短信，可以通过以下方式 设置代理
       //RestClient::setProxy_host("127.0.0.1");
       //RestClient::setProxy_port(8080);

       $response = RestClient::getResponse($request);
       print_r($response);

```

# API参考
API或输入参数相关问题，请查阅[API文档](http://support.hwclouds.com/api-smn/zh-cn_topic_0036017317.html)
