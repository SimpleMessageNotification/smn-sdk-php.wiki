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
       use SMN\Client\DefaultSmnClient as DefaultSmnClient;

       // 以用户名、密码、DomainName、访问的区域实例化client
      $client = new DefaultSmnClient(
                        'YourAccountUserName',
                        'YourAccountDomainName',
                        'YourAccountPassword',
                        'YourRegionName');

       //设置发送短信请求体对象
       $smnRequest = new SMN\Request\Sms\SmsPublishRequest();
       $smnRequest->setEndpoint('86136*****587')
            ->setSignId('6be340e91e5241e4b5d85837e6709104')
            ->setMessage('您的验证码是:12346，请查收');
       $response = $client->sendRequest($smnRequest);
       print_r($response->isSuccess());
       print_r($response->body);

```

# API参考
API或输入参数相关问题，请查阅[API文档](http://support.hwclouds.com/api-smn/zh-cn_topic_0036017317.html)
