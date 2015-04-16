# YATE
YATE stands for Yet Another Telephony Engine. Official yate site is [[http://yate.null.ro/]].
I made several adaptations of this great project, most notably, I made debian packages for my local use.

## GIT Repository
This repository intended to provide **git** mirror of yate repository and to share my additions with community.

Available branches:

### upstream
This is a mirror of YATE SVN trunk.
It is updated from http://yate.null.ro/svn/yate every 20 minutes from 09 till 23 hours, 01:11, 03:11 and 06:11 (MSK).

### deb
This is (almost) unmodified yate with my debian packaging information appended.
**NOTE:** Due to the absence of required debian packages, packaged version is somehow limited:

* No wanpipe support
* No tdmcard support
* No iLBC nor AMR codecs

Also, _alsachan_ and _jabberclient_ modules are moved from _modules/client_ into _modules_ and resides in libyate package, not in yate-qt4 (as someone might expect). It is sometimes very handy to have these on server too.

Branch **deb** is automatically updated evey night at 02:19 (MSK). Logs can be found here: [[http://debian.ctm.ru/~yatedeb/]]

Nightly builds for debian stable, testing and unstable is available in [[Our Debian Repository|DebianRepository]].

### master
This is my own working branch. Here is [[differences list|MyChanges]].

__Important:__ If you are using this branch and have some issues, please make sure that cause is not in my changes before bothering original authors. Feel free to contact me (see contact info at the bottom of this page).

--------------
Yate configurtion, required to connect to the Multifon (http://www.multifon.ru/) and external module to send SMS can be found [[here|Multifon-sms]]

--------------
My attempts to add WebRTC support is also available. Read [[here|WebRTC]].

## About myself
I am not a native english speaker, so there should be a bunch of mistakes.

You can reach me via email or jabber _vir (a) ctm.ru_. Also, join #yate at FreeNode, my nick is _virrus_.

