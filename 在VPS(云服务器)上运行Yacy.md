以Debian系统为例，其余Linux系统可以按照类似思路进行。
1. 使用PUTTY等软件进入VPS。
2. 运行 `apt update`
3. 运行 `apt install default-jre openjdk-8-jdk ant zip` (安装编译运行相关软件)
4. 运行 `wget https://github.com/yacy/yacy_search_server/archive/master.zip` (Yacy的最新版本)
5. 运行 `unzip master.zip`
6. 运行 `cd yacy_search_server-master`
7. 运行 `ant clean all` (编译 Yacy)
7. 运行 `./startYACY.sh`
8. 运行 `cd bin`
9. 运行 `./passwd.sh newpassword` （修改管理用户密码）
10. 在本地浏览器中打开网址 `http://你vps的ip:8090` , 并以`admin`用户登录后台操作，输入密码`newpassword`。关闭PUTTY等软件。