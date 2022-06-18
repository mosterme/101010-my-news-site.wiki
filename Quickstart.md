# download and install a recent saxon
Have a recent version of Saxon version installed. See [[Requirements]].
```bash
pi@raspberry:~ $ which saxon && cat `which saxon`
/home/pi/bin/saxon
java -jar /usr/share/java/Saxon-HE.jar "$@"
```
# clone the repo and test the setup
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
# create cron job to update the site
```bash
pi@raspberry:~ $ crontab -l
# m h dom mon dow   command
@weekly cd /home/pi/proj/101010/ && git pull # (optional) weekly git pull in the project folder
@hourly cd /home/pi/proj/101010/ && /home/pi/bin/saxon -xsl:101010.xsl -s:config.xml -o:index.html
```
# create symlink in /var/www/html
```
pi@raspberry:~ $ ll /var/www/html/101010
lrwxrwxrwx 1 root root 20 Jun 12 16:11 /var/www/html/101010 -> /home/pi/proj/101010
```
