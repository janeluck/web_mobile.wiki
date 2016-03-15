##Welcome to the web_mobile wiki!

###1. fork主分支生成自己的库

+ https://hgcode.yonyouup.cn/web/web_mobile  

+ 右上角  options -> fork
+ Fork name: web_mobile_yuanxiaomin (出现名字的地方都改成自己的)


###2. 在91环境上生成自己的代码

+ 连接ssh
 

+ clone代码
  ```
  $ hg clone https://hgcode.yonyouup.cn/web/web_mobile_yuanxiaomin   ~/web_mobile
  ```

###3. 部署

+ 生成缓存文件夹并赋读写权限

  ```
  $ mkdir   ~/web_mobile/cache

  $ chmod 777  ~/web_mobile/cache
  ```
+ 生成有效的配置文件
  ```
  $ cp   /tmp/ckFrontend_share/config.php    ~/web_mobile/config/config.php

  $ cp  ~/web_mobile/config/redis.php-dist    ~/web_mobile/config/redis.php
  ```

### 4. 新建本地分支

+ 默认是在default上，新建开发分支

  ```
  $ cd ~/web_mobile

  $ hg branch yuanxiaomin_v2.2
  ```

###5. 开发环境连接：


+ [访问链接](http://10.11.81.38:785/report/check/reportgrid?userid=108&date=2016-02&ctype=3&dateType=2&token=d1f67ff5d92c6555a28bb6ae32108fe11a33227e&irepid=usecheck)
(端口号换成自己的)


+ [token生成地址](http://10.11.81.38:91/common/login/loginAll?username=yuanjinga@yonyou.com&password=111111&client_id=snsadr&client_secret=40294b7d3fa45a0667fcd43f3d7bb279)
(字段名称： `access_token`)

###6. hg配置

+ 编辑 ~/web_mobile/.hg/hgrc

  ```
  [paths]
  default = https://hgcode.yonyouup.cn/web/web_mobile
  default-push = https://hgcode.yonyouup.cn/web/web_mobile_yuanxiaomin
  ```