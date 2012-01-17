# Our Debian repository

Add the following to your /etc/apt/sources.list:

```sources.list
deb http://debian.ctm.ru/nightly/ stable main non-free
deb-src http://debian.ctm.ru/nightly/ stable main non-free
#deb http://debian.ctm.ru/nightly/ testing main non-free
#deb-src http://debian.ctm.ru/nightly/ testing main non-free
#deb http://debian.ctm.ru/nightly/ unstable main non-free
#deb-src http://debian.ctm.ru/nightly/ unstable main non-free
```

Or if you are brave enough to test my additions, use theese lines instead:
```sources.list
deb http://debian.ctm.ru/vir/ stable main non-free
deb-src http://debian.ctm.ru/vir/ stable main non-free
#deb http://debian.ctm.ru/vir/ testing main non-free
#deb-src http://debian.ctm.ru/vir/ testing main non-free
#deb http://debian.ctm.ru/vir/ unstable main non-free
#deb-src http://debian.ctm.ru/vir/ unstable main non-free
```

To import repository public key:
```sh
wget -O - http://debian.ctm.ru/logs/repository_key.asc | sudo apt-key add -
```
