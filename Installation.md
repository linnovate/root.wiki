## Ubuntu 14-04 LTS


* **install node**
```
wget -qO- https://deb.nodesource.com/setup_4.x | sudo bash -
sudo apt-get install --yes nodejs
```
* **Install npm (version 2)**
```
sudo npm -g install npm@latest-2
```
* **Install mongodb**
```
sudo apt-get install --yes mongodb
```
* **Install git**
```
sudo apt-get install --yes git
```
* **Install bower**
```
sudo npm install -g bower
```
* **Install gulp**
```
sudo npm install -g gulp
```
* **mean**
```
touch /home/--user name--/.mean
```
* **Run icu**
```
git clone --branch 0.3 https://github.com/linnovate/icu.git Desktop/icu

Change in bower.json :
From:
"angular-ui-router": "#master"
To:
"angular-ui-router": "latest"

bower install

In:
/home/as/Desktop/icu/packages/custom/icu/server/routes/icu.js
Mark:
  //app.route(/^((?!\/hi\/).)*$/).all(authorization);

In:
/home/as/Desktop/icu/packages/custom/general/server/routes/users.js
Change From:
//apiUri = config.api.uri
To:
apiUri = "http://localhost:3000"

```



