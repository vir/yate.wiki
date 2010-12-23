Welcome to my wiki!
# YATE
YATE stands for Yet Another Telephony Engine. Official yate site is [[http://yate.null.ro/]].
I made several adaptations of this great project, most notably, i made debian packages for my local use.

# Repository
This repository intended to provide **git** mirror of yate repository and to share my additions with community.

**Please note**
I am not a native english speaker, so there should be a bunch of mistakes. Please feel free to correct them.

You can reach me via email of jabber _vir (a) ctm.ru_. Also, join #yate at FreeNode, my nick is _virrus_.

# Branches:
## upstream
This is a mirror of YATE SVN trunk.
It is updated from http://yate.null.ro/svn/yate every 20 minutes from 09 till 23 hours, 01:11, 03:11 and 06:11 (MSK).

## deb
This is (almost) unmodified yate with my debian packaging information appended.
**NOTE:** Due to the absence of required debian packages, packaged version is somehow limited:

* No wanpipe support
* No tdmcard support
* No iLBC nor AMR codecs

Also, _alsachan_ module moved from _modules/client_ into _modules_ and resides in libyate package, not in yate-qt4 (as someone might expect). It is sometimes very handy to have it on server too.

Branch **deb** is automatically updated evey night at 02:19 (MSK). Logs can be found here: [[http://vir.otvt.ru/~yatedeb/]]

Nightly builds for debian stable, testing and unstable is available in our debian repository.
Add the following to your /etc/apt/sources.list:

```sources.list
deb http://debian.ctm.ru/debian/ stable main non-free
deb-src http://debian.ctm.ru/debian/ stable main non-free
```

To import repository public key:
```sh
wget -O - http://debian.ctm.ru/debian/repository_key.asc | sudo apt-key add -
```

## master
This is my own working branch.

