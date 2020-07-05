https://helpcenter.onlyoffice.com/server/linux/community/linux-installation.aspx

System requirements
* CPU dual core 2 GHz or better
* RAM 2 GB or more
* HDD at least 2 GB of free space
* Additional requirements at least 4 GB of swap


Additional requirements
* Mono: version 4.2 or later
* MySQL: version 5.7 or later
* Node.js: version 8.12.0
* NGINX

1. apt install dirmngr gnupg apt-transport-https ca-certificates curl openjdk-11-jdk nginx

2. Install MySQL see https://linuxize.com/post/how-to-install-mysql-on-debian-10/<br>
3. Install Mono<br>
`apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`<br>
`sh -c 'echo "deb https://download.mono-project.com/repo/debian stable-buster main" > /etc/apt/sources.list.d/mono-official-stable.list'`<br>
`apt update`<br>
`apt install mono-complete`<br>

4. Install Node.js<br>
`apt install nodejs npm`<br>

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

