Take Debian for example.
1. run `apt update`
2. run `apt install default-jre ant` (install java and ant)
3. run `wget https://github.com/yacy/yacy_search_server/archive/master.zip` (the latest version of Yacy)
4. run `unzip master.zip`
5. run `cd yacy_search_server-master`
6. run `ant clean all` (compile Yacy)
7. run `./startYACY.sh`