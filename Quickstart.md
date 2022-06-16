## download / install a recent saxon
```bash
pi@raspberry:~ $ sudo apt install libsaxonhe-java
```
```bash
pi@raspberry:~ $ echo java -jar /usr/share/java/Saxon-HE-9.9.1.5.jar \"\$\@\" > /home/pi/bin/saxon
```
```bash
pi@raspberry:~ $ which saxon && cat `which saxon`
/home/pi/bin/saxon
java -jar /usr/share/java/Saxon-HE-9.9.1.5.jar "$@"
```
## clone the repo and test the setup
```bash
pi@raspberry:~/proj/101010 $ saxon -xsl:101010.xsl -s:config.xml -o:output.html && head output.html
<!DOCTYPE HTML>
<html>
   <head>
      <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
      <title>101010 - my news site - 16:10:55</title>
      <link rel="stylesheet" type="text/css" href="assets/common.css">
      <link rel="stylesheet" type="text/css" href="assets/blue.css">
      <link rel="stylesheet" type="text/css" href="assets/101010.css">
   </head>
```
## create a cron job to update the site
```bash
pi@raspberry:~ $ crontab -l
# m h dom mon dow   command
@daily  cd /home/pi/proj/101010/ && git pull # (optional) daily git pull in the project folder
@hourly cd /home/pi/proj/101010/ && /home/pi/bin/saxon -xsl:101010.xsl -s:config.xml -o:index.html
```
## create a sym link for the webserver
```bash
pi@raspberry:~ $ ll /var/www/html/101010
lrwxrwxrwx 1 root root 20 Jun 12 03:11 /var/www/html/101010 -> /home/pi/proj/101010
```
