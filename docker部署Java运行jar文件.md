# # docker部署Java运行jar文件


`docker pull java`

运行 jar

`docker run -d --restart=always  -p 9090:9090 -v /home/account.jar:/usr/account.jar  --name account java  java -jar /usr/account.jar`

打包一个可运行的springboot项目 account.jar


docker ps

在这里插入图片描述

