# Our Debian repository

Add the following to your /etc/apt/sources.list:

```sources.list
deb http://debian.ctm.ru/debian/ stable main non-free
deb-src http://debian.ctm.ru/debian/ stable main non-free
#deb http://debian.ctm.ru/debian/ testing main non-free
#deb-src http://debian.ctm.ru/debian/ testing main non-free
#deb http://debian.ctm.ru/debian/ unstable main non-free
#deb-src http://debian.ctm.ru/debian/ unstable main non-free
```

To import repository public key:
```sh
wget -O - http://debian.ctm.ru/debian/repository_key.asc | sudo apt-key add -
```
