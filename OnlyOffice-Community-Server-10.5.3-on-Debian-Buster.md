
1. apt install dirmngr gnupg apt-transport-https ca-certificates curl openjdk-11-jdk nginx

2. Install MySQL see https://linuxize.com/post/how-to-install-mysql-on-debian-10/<br>
3. Install Mono see https://linuxize.com/post/how-to-install-mono-on-debian-10/

4. Install elasticsearch<br>
`cd /tmp`<br>
`curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.5.0.deb`<br>
`apt install elasticsearch-6.5.0.deb`<br>

5. mono-webserver-hyperfastcgi <br>
`echo "deb https://d2nlctn12v279m.cloudfront.net/repo/mono/ubuntu bionic main" | tee /etc/apt/sources.list.d/mono-extra.list` <br>
`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys CB2DE8E5`<br>
`apt update`<br>
`apt install mono-webserver-hyperfastcgi`<br>

6. Install onlyoffice-communityserver<br>
`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys CB2DE8E5`<br>
`echo "deb https://download.onlyoffice.com/repo/debian squeeze main" | tee /etc/apt/sources.list.d/onlyoffice.list`<br>
`apt install onlyoffice-communityserver`<br>

