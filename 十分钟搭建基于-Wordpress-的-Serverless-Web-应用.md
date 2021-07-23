
本文介绍了如何快速部署 wordpress 网站到阿里云[函数计算](https://help.aliyun.com/product/50980.html?spm=a2c4g.11186623.2.16.4ca15580zq2hcF)平台实现 serveless web 应用搭建。你将了解以下内容:

* Serveless 应用概述
  * 解决方案模型
  * Serveless 方案与传统自建 web 方案对比
* 函数计算运行 PHP 框架原理
  * 传统服务器 PHP 运行原理
  * FC 驱动 PHP 工程原理
* 创建实例
  * 准备工作
  * 操作步骤
* FAQ

相关参考文档:[十分钟上线-函数计算玩转 WordPress](https://yq.aliyun.com/articles/640912)
## Serveless 应用概述

### 解决方案模型

![image](https://yqfile.alicdn.com/aa24a63302dfac74a54fbada4b273361bf5d179b.png)

如上图所示，当多个用户同对外提供的 url 访问 web 服务的时候，函数计算平台会自动伸缩，提供足够的执行实例来响应用户高达每秒上千次的请求，同时通过完善的监控设施来监控函数运行的情况。

### Serveless 方案与传统自建 web方案对比

| 对比内容       | 成本                                                   | 稳定性                                                       |
| -------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| 基于 VM 方案   | 22.8元/月（使用 ecs.t5-lc1m1.small）                   | 服务器和数据库在同一台VM, 均无主备容灾，同时该规格的主机本身性能弱。 |
| 轻量应用服务器 | 60元/月（1vCPU 1GB 1Mbps 20GB[ssd]）                   | 服务器和数据库在同一台VM, 均无主备容灾，同时该规格的主机本身性能弱 |
| 函数计算       | 大约1元/月（sqlite3 版本)<br>大约26元/月（mysql 版本） | 高 （此处应给出合理的解释）                                  |

[函数计算完整费用详情](https://help.aliyun.com/document_detail/137980.html) | [NAS 定价](https://www.alibabacloud.com/zh/product/nas/pricing?spm=a2c4g.11186623.2.24.25d555808UcbUI)

综上所述，在低成本网站应用中，函数计算具有明显的成本优势。当业务规模扩大需要切换至高性能网站时，并没有技术成本（可能需要更换更强的关系型数据库）。通过预付费，财务成本增长也可以平滑过渡。
>说明：切换高性能网站请参考文末[FAQ](https://github.com/Fuyulu/Hello-world/wiki/%E5%8D%81%E5%88%86%E9%92%9F%E6%90%AD%E5%BB%BA%E5%9F%BA%E4%BA%8E-Wordpress-%E7%9A%84-Serverless-Web-%E5%BA%94%E7%94%A8#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) 问题1。


## 函数计算运行 PHP 框架原理

在具体操作部署之前， 先简单梳理一遍函数计算运行 PHP 框架原理。

### 传统服务器 PHP 运行原理
原理示意图：
![img](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/732e92e40562708356353ce5e3bca844.png)

Nginx代码示例:

![img](http://ata2-img.cn-hangzhou.img-pub.aliyun-inc.com/6a7b8d30248da69d769b57cc55628d9a.png)

从上面原理示意图我们可以看出，Web 服务器根据 conf 中 location将 PHP 脚本交给 php-fpm 去解析，然后将解析后的结果返回给 client 端。

### FC 驱动 PHP 工程原理

![image](https://yqfile.alicdn.com/9ba22559dbe485c6ab2d39ab86f511c2383d97eb.png)

说明：

* 函数计算的执行环境实例相当于传统 web 服务的 Apache/Nginx。
* 用户函数相当于实现 Apache/Nginx 的 conf 中 location。
* 用户将 web 网站部署在 NAS，然后挂载 NAS 到函数的执行环境，比如下文的`/mnt/auto`目录（此处建立索引）。
* Wordpress 入口函数代码:

```
  <?php
use RingCentral\Psr7\Response;

function handler($request, $context): Response
{
    $host = "hz.mofangdegisn.cn";
    $root_dir = '/mnt/auto/wordpress'; // nas dir
    $uri = $request->getAttribute("requestURI");
    $uriArr = explode("?", $uri);
    // default php / or /wp-admin/
    if (preg_match('#/$#', $uriArr[0]) && !(strpos($uri, '.php'))) {
        $uriArr[0] .= "index.php";
        $uri = implode($uriArr);
    }
    //php script
    if (preg_match('#\.php.*#', $uri)) {
        try{
            $resp = $GLOBALS['fcPhpCgiProxy']->requestPhpCgi(
                    $request, $root_dir, "index.php",
                    ['HTTP_HOST' => $host, 'SERVER_NAME' => $host, 'SERVER_PORT' => '80'],
                    ['debug_show_cgi_params' => true, 'readWriteTimeout' => 15000]
                );
            return $resp;

        } catch (Exception $e){
            $GLOBALS['fcPhpCgiProxy'] = new \ServerlessFC\PhpCgiProxy();
            $resp = $GLOBALS['fcPhpCgiProxy']->requestPhpCgi(
                    $request, $root_dir, "index.php",
                    ['HTTP_HOST' => $host, 'SERVER_NAME' => $host, 'SERVER_PORT' => '80'],
                    ['debug_show_cgi_params' => true, 'readWriteTimeout' => 15000]
                );
            return $resp;
        } 
    } else {
        // static files, js, css, jpg ...
        $filename = $root_dir . explode("?", $uri)[0];
        $filename = rawurldecode($filename);
        $handle = fopen($filename, "r");
        $contents = fread($handle, filesize($filename));
        fclose($handle);
        $headers = [
            'Content-Type' => $GLOBALS['fcPhpCgiProxy']->getMimeType($filename),
            'Cache-Control' => "max-age=8640000",
            'Accept-Ranges' => 'bytes',
        ];
        return new Response(200, $headers, $contents);
    }
}
```

其中函数计算为用户提供了一个 `$GLOBALS['fcPhpCgiProxy']` 对象用来和 php-fpm 进行交互，对PHP 工程中的 php 文件进行解析，该对象提供了两个重要的接口:

  * requestPhpCgi

```
1. requestPhpCgi($request, $docRoot, $phpFile = "index.php", $fastCgiParams = [], $options = [])
```

内容|解释
----|------
$request|跟 php http invoke 入口的参数一致
$docRoot|Web 工程的根目录
$phpFile|用于拼接 cgi 参数中的 SCRIPT_FILENAME 的默认参数
$fastCgiParams|函数计算内部尽量根据 $request给您构造 default cgi params, 但是如果您不是想要的，可以使用$fastCgiParams覆盖一些参数 (reference: cgi)
$options|array类型，可选参数， debug_show_cgi_params 设为 true ，会打印每次请求 php 解析时候的 cgi 参数， 默认为 false ；readWriteTimeout 设置解析的时间， 默认为 5 秒

如果您有兴趣， 可以了解下函数计算 PHP Runtime:

* [PHP 入口函数](https://help.aliyun.com/document_detail/89029.html?spm=a2c4g.11186623.6.564.1e791cb3eVScaH)

* [PHP 执行环境](https://help.aliyun.com/document_detail/89032.html?spm=a2c4g.11186623.6.566.49815db2RWZzqb)

## 创建实例

### 准备条件

在开始创建实例前，需要开通函数计算服务，NAS文件存储服务。

* [免费开通函数计算](https://statistics.functioncompute.com/?spm=a2c4g.11186623.2.33.63455580ziE032&title=ServerlessWordpress&theme=ServerlessWeb&author=rsong&src=article&url=http://fc.console.aliyun.com)
* [免费开通文件存储服务NAS](https://nas.console.aliyun.com/)

Wordpress 演示账号：

* Demo 示例效果[入口](http://hz.mofangdegisn.cn)
* Demo 后台登陆[入口](http://hz.mofangdegisn.cn/wp-login.php)
  * 账号：fc-test-user
  * 密码：fc-test-pwd)

### 操作步骤

#### **步骤一：安装最新的 Fun 工具**

* 安装 [nodejs](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions-enterprise-linux-fedora-and-snap-packages)（版本为8.x 最新版或者10.x 、12.x）
* 安装 [funcraf](https://github.com/alibaba/funcraft/blob/master/docs/usage/installation-zh.md)

#### **步骤二：Clone 工程**

`git clone https://github.com/awesome-fc/fc-wordpress.git`

#### **步骤三：根据需要使用的数据库进入不同的目录**

选择 mysql 或者 sqlite3 数据库，复制.env_example 文件重命名为.env, 修改.env文件中的信息为自己的信息。

根据所选数据库参考不同操作步骤：

**使用 mysql 数据库：**

  1. 进入目录 fc-wp-mysql

```
fun nas init
fun nas info
```

>fun nas init: 初始化 NAS, 基于您的 .env 中的信息获取(已有满足条件的nas)或创建一个同region可用的nas如果你没有修改 templata.yml 中的配置 service名字， 那么则可以进入下一步；如果有修改，会在当前目录生成新的目录 .fun/nas/auto-default/{serviceName} (fun nas info 可以列出新的目录), 将默认目录下的 .fun/nas/auto-default/fc-wp-mysql/wordpress 的wordpress目录拷贝到 .fun/nas/auto-default/{serviceName} 下，同时可以删除目录 .fun/nas/auto-default/fc-wp-mysql/wordpress。

  2. 上传 wordpress 网站到 NAS

```
fun nas sync
fun nas 1s nas:///mnt/auto/
```

>fun nas sync: 将本地 NAS 中的内容（.fun/nas/auto-default/fc-wp-mysql）上传到 NAS 中的 fc-wp-mysql 目录。
>fun nas ls nas:///mnt/auto/: 查看我们是否已经正确将文件上传到了 NAS。

**使用 sqlite3 数据库：**

  1. 进入目录 fc-wp-sqlite

```
fun nas init
fun nas info
```

>fun nas init: 初始化 NAS, 基于您的 .env 中的信息获取(已有满足条件的nas)或创建一个同region可用的nas。
>如果你没有修改 templata.yml 中的配置 service名字， 那么则可以进入下一步； 如果有修改， 会在当前目录生成新的目录 .fun/nas/auto-default/{serviceName} (fun nas info 可以列出新的目录), 将默认目录下的 .fun/nas/auto-default/fc-wp-sqlite/wordpress 的wordpress目录拷贝到 .fun/nas/auto-default/{serviceName} 下， 同时可以删除目录 .fun/nas/auto-default/fc-wp-sqlite/wordpress。

  2. 本地完成安装过程， 初始化 sqlite3 数据库

  * 在目录 .fun/nas/auto-default/fc-wp-sqlite/wordpress 中输入命令：

    ```
      php -S 0.0.0.0:80
    ```

  * 修改 host 文件，添加 127.0.0.1 `hz.mofangdegisn.cn`

>linux/mac : vim /etc/hosts
>windows7: C:\Windows\System32\drivers\etc
>其中 hz.mofangdegisn.cn 是您预先准备的域名。

  * 通过浏览器输入 hz.mofangdegisn.cn， 这个时候没有mysql数据库设置页面，完成 wordpress 安装过程。

>成功安装以后， 这个时候， .fun/nas/auto-default/fc-wp-sqlite/wordpress/wp-content 下面应该有一个 database 的目录， ls -a 查看， 应该有 .ht.sqlite 这个 sqlite3 数据库文件。

  * 回退 host 文件的修改

>注意: 中间修改 host 的目的是初始化 sqlite3 数据库的时候,base site url 是提前准备的域名，而不是 127.0.0.1 。

  3. 上传 wordpress 网站到 NAS

```
fun nas sync
fun nas ls nas:///mnt/auto/
```

>`fun nas sync`:将本地 NAS 中的内容（.fun/nas/auto-default/fc-wp-sqlite）上传到 NAS 中的 fc-wp-sqlite 目录。
>`fun nas ls nas`:///mnt/auto/: 查看我们是否已经正确将文件上传到了 NAS。

#### **步骤四：部署函数到FC平台**

按以下步骤将函数部署到云平台：

  1. 修改 index.php 中的 $host 中的值。
  2. 修改 template.yml LogConfig 中的 Project, 任意取一个不会重复的名字即可。
  3. 修改 template.yml 自定义域名为自己提前准备好的域名。
  4. 执行 `fun deploy`。

完成上述全部过程后，登陆[控制台](https://fc.console.aliyun.com)可以看到 service 和函数已经创建成功，并且 service 也已经正确配置。
通过浏览器打开自己之前配置的域名，比如本操作实例中的hz.mofangdegisn.cn。

* mysql 版本数据库， 可以直接跟传统的 wordpress 一样，直接进入安装过程。
* sqlite3 版本数据库， 由于之前已经完成初始化，可以直接进入网站首页或网站后台。

## 常见问题

1.函数计算能开发高性能高可用网站吗？
   
  可以，使用函数计算的[单实例多并发功能](https://help.aliyun.com/document_detail/144586.html?spm=a2c4g.11186623.2.38.25d55580oHciWL)，并选择高性能数据库（比如[云数据库PolarDB](https://help.aliyun.com/product/58609.html?spm=a2c4g.11186623.2.39.25d55580LH4748)）。

如有必要还可以添加以下优化：

- [预留实例消除冷启动](https://help.aliyun.com/document_detail/140338.html) + [预付费优化成本](https://help.aliyun.com/document_detail/138831.html)
- [极速型 NAS](https://www.aliyun.com/product/nas)
- OSS 对象存储 + CDN 来存储和分发静态资源

>目前 PHP Runtime 并不支持单实例多并发, 使用 Custom Runtime，可以将基于传统模式 nginx + php-fpm + mysql 开发的网站直接简单无缝迁移到函数计算平台，示例工程 [customruntime-php](https://github.com/awesome-fc/customruntime-php)。
>
>[使用OSS对Wordpress进行图片动静分离](https://yq.aliyun.com/articles/2996)

2.使用低成本 sqlite3 版本的网站， 冷启动第一次打开很慢怎么办？
   
  用一个 timer trigger 的函数 keep warm。

3.使用低成本 sqlite3 版本的网站， 能支持多大的qps？
   
  由 sqlite3 数据库性能决定，以下为压测结果案例：![image](https://yqfile.alicdn.com/55efd81ee20d5133fd82c6a5401037bb836ff0ee.png)

每次压力增大时候，都有些冷启动比较慢的情况，但是支持从压测结果来看支持 50 QPS 是没有疑问的，足够支持一些中小网站。

4.使用其他语言基于函数计算开发 serverless 网站可以吗？
   
  可以， 比如 python: [https://yq.aliyun.com/articles/603249](https://yq.aliyun.com/articles/603249?spm=a2c4g.11186623.2.47.25d555807A8s0f) , 或者直接使用 custom runtime， 内置了 java、python 和 node, 请参考[Custom Runtime 用户手册](https://help.aliyun.com/document_detail/132044.html?spm=a2c4g.11186623.2.48.25d555807A8s0f) , [Custom Runtime 使用集锦](https://yq.aliyun.com/articles/728321?spm=a2c4g.11186623.2.49.25d555807A8s0f)。

