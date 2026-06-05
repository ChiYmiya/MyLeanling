# mysql5.7zip安装和navicat破解安装

## mysql5.7zip安装

1. 解压

2. 配置环境变量

   在path里配置上mysql的bin目录即可

3. 新建MySQL的Data文件夹（**此文件夹必须为空**）

4. 配置my.ini文件

   复制后，修改对应目录即可。**注意双反斜杠**（win10下）。

   ```txt
   [mysqld]
   # 设置3306端口
   port=3306
   # 设置mysql的安装目录
   basedir="C:\\soft\\mySQL"
   # 此处目录应该改为/反斜杠，根据自己解压目录设置
   # 设置mysql数据库的数据的存放目录
   datadir="C:\\soft\\mySQL\\Data"
   # 此处同上
   # 允许最大连接数
   max_connections=200
   # 允许连接失败的次数。这是为了防止有人从该主机试图攻击数据库系统
   max_connect_errors=10
   # 服务端使用的字符集默认为UTF-8
   character-set-server=utf8
   # 创建新表时将使用的默认存储引擎
   default-storage-engine=INNODB
   # 默认使用“mysql_native_password”插件认证
   default_authentication_plugin=mysql_native_password
   [mysql]
   # 设置mysql客户端默认字符集
   default-character-set=utf8
   [client]
   # 设置mysql客户端连接服务端时默认使用的端口
   port=3306
   default-character-set=utf8
   ```

5. 初始化MySQL配置文件（Data文件夹配置）使用**管理员dos命令**。

   ```sql
   mysqld --initialize-insecure --user=mysql
   mysqld install
   net start mysql
   ```

   <img src="C:/Users/Sakura/AppData/Roaming/Typora/typora-user-images/image-20230323201003139.png" alt="image-20230323201003139" style="zoom:80%;" />

6. 用管理员的cmd进入mysql

   ```apl
   mysql -u root -p
   ```

   此时没有密码，直接回车进入即可。

   <img src="C:\Users\Sakura\AppData\Roaming\Typora\typora-user-images\image-20230323113111809.png" alt="image-20230323113111809" style="zoom:80%;" />

7. 设置密码

   ```sql
   update mysql.user set authentication_string=password('123') where user='root' and Host = 'localhost';
   ```

   此时密码为123

   刷新账户

   ```sql
   flush privileges;
   ```

   退出当前账户

   ```sql
   \p
   ```

8. 重试密码登录即可。

## navicat破解安装

链接内附破解补丁。在进入时过期时间无效即破解成功

<img src="C:\Users\Sakura\AppData\Roaming\Typora\typora-user-images\image-20230323114146100.png" alt="image-20230323114146100" style="zoom:50%;" />

链接：https://pan.quark.cn/s/584bfdc386c2
提取码：yZfq

## navicat连接mysql5.7

连接名随意设置。密码为root密码。

<img src="C:/Users/Sakura/AppData/Roaming/Typora/typora-user-images/image-20230323114637844.png" alt="image-20230323114637844" style="zoom:50%;" />

测试连接

<img src="C:/Users/Sakura/AppData/Roaming/Typora/typora-user-images/image-20230323114731681.png" alt="image-20230323114731681" style="zoom:70%;" />

到此步完成。