Take Debian for example.
1. enter the vps as root user using putty
1. run `apt update`
2. run `apt install default-jre` (install java)
3. run `wget https://github.com/luccioman/yacy_search_server/releases/download/Release_1.921.9828-dev/yacy_v1.921_20181121_9828.tar.gz` (the latest release version of Yacy)
4. run `tar xvpfz yacy_v1.921_20181121_9828.tar.gz`
5. run `cd yacy`
6. run `./startYACY.sh`
7. run `cd bin`
8. run `./passwd.sh newpassword`
9. open the `http://your vps's ip:8090` in your local browser, and log in as `admin` with `newpassword`.