# docker部署Java运行jar文件

Youngmon#
0.12
2019.12.10 08:09:46
字数 19
阅读 123
拉取java

docker pull java

运行 jar

docker run -d --restart=always  -p 9090:9090 -v /home/account.jar:/usr/account.jar  --name account java  java -jar /usr/account.jar

打包一个可运行的springboot项目 account.jar


docker ps

在这里插入图片描述

