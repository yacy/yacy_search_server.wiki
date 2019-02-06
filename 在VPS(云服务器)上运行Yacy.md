以Debian系统为例，其余Linux系统可以按照类似思路进行。
1. 使用PUTTY等软件进入VPS。
2. 运行 `apt update`
3. 运行 `apt install default-jre` (安装 java)
4. 运行 `wget https://github.com/luccioman/yacy_search_server/releases/download/Release_1.921.9828-dev/yacy_v1.921_20181121_9828.tar.gz` (Yacy的最新版本，luccioman是Yacy的开发者)
5. 运行 `tar xvpfz yacy_v1.921_20181121_9828.tar.gz`
6. 运行 `cd yacy`
7. 运行 `./startYACY.sh`
8. 运行 `cd bin`
9. 运行 `./passwd.sh newpassword` （修改管理用户密码）
10. 在本地浏览器中打开网址 `http://你vps的ip:8090` , 并以`admin`用户登录后台操作，输入密码`newpassword`。关闭PUTTY等软件。