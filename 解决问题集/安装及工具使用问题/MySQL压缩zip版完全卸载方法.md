# MySQL压缩zip版完全卸载方法

1. 管理员dos命令停止服务

   ```txt
   net stop mysql
   ```

2.  删除MySQL服务

   ```txt
   sc delete mysql
   ```

3. 清理注册表：

   HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\Eventlog\Application\MySQL 目录删除

   HKEY_LOCAL_MACHINE\SYSTEM\ControlSet002\Services\Eventlog\Application\MySQL 目录删除

   HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Eventlog\Application\MySQL 目录删除

   （ControlSet002文件夹不一定存在，也可能是005，007）。

4.  包括清理Program三大件 x86，file。

5.  到此完全删除。