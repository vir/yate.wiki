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
This is my own working branch.

Most notably differences from original code:

* Added debian packaging info.
* Applied [[patch #143|http://yate.null.ro/mantis/view.php?id=143]] - this is a live saver if you use OpenVox E1 card.
* Added g726 codec, stolen from rather old asterisk sources (actually, they borrowed it somwhere too). I think, it is permitted by GPL, as far as i point where code is from. May be i am wrong - please let me know. It is planned to extract it as a separate module.
* Added E1 inbound overlap-dialing (overlap sending) support. Overlap dialing is vital for me.
* Updated Yate.pm perl module to support tcp-connected external modules.
* Several database and postgres-related improvements:
   * Jabber client caps update can be stored to database.
     [view](/vir/yate/commit/a7695654124b70a11e395719290a8ef5066d20cf)
     [patch](/vir/yate/commit/a7695654124b70a11e395719290a8ef5066d20cf.patch)
   * Support for routing query
     ([register module](http://yate.null.ro/pmwiki/index.php?n=Main.Register))
     to return arbitrary number of message parameters (at cost of missing fallback routing)
     as key-value pairs. This allows, for example, building "new-style" parameters
     for [callfork module](http://yate.null.ro/pmwiki/index.php?n=Main.Callfork).
     [view](/vir/yate/commit/988c55b7c9e19815956f73a9ad3c641f7ae96879)
     [patch](/vir/yate/commit/988c55b7c9e19815956f73a9ad3c641f7ae96879.patch)
   * Added `${$hstore}` query substitution parameter support. It is
     replaced with all message parameters, serialized as postgres's
     [hstore](http://www.postgresql.org/docs/9.2/interactive/hstore.html)
     external representation.
     [view](/vir/yate/commit/0fa7f90f87e76ff67ea7fb83433a18ae489f687e)
     [patch](/vir/yate/commit/0fa7f90f87e76ff67ea7fb83433a18ae489f687e.patch)
   * Added support for Postgres's
     [asynchronous notifications](http://www.postgresql.org/docs/9.2/interactive/sql-notify.html)
     When notification is received, database module enqueues `database.notify`
     message with notification details.
     [view](/vir/yate/commit/802470f29a6fcdbc42e4f2e3139e111e8db4b8f6)
     [patch](/vir/yate/commit/802470f29a6fcdbc42e4f2e3139e111e8db4b8f6.patch)
   * Negation of message sniffer filter regexp matching
     [view](/vir/yate/commit/6ade575bfcb0ff336366ac706af921c70fbf544e)
     [patch](/vir/yate/commit/6ade575bfcb0ff336366ac706af921c70fbf544e.patch)

__Important:__ If you are using this branch and have some issues, please make sure that cause is not in my changes before bothering original authors. Feel free to contact me (see contact info at the bottom of this page).

--------------
Yate configurtion, required to connect to the Multifon (http://www.multifon.ru/) and external module to send SMS can be found [[here|Multifon-sms]]

## About myself
I am not a native english speaker, so there should be a bunch of mistakes.

You can reach me via email or jabber _vir (a) ctm.ru_. Also, join #yate at FreeNode, my nick is _virrus_.

