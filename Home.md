Welcome to my yate repository wiki!

Official yate site is [[http://yate.null.ro/]]

# Branches:
## upstream
This is a mirror of YATE SVN trunk.
It is updated from http://yate.null.ro/svn/yate every 20 minutes from 09 till 23 hours, 01:11, 03:11 and 06:11 (MSK).

## deb
This is unmodified yate with my debian packaging information appended.
It is updated evey night at 02:19 (MSK).

Logs can be found here: [[http://vir.otvt.ru/~yatedeb/]]

**NOTE:** Due to the absence of required debian packages, packaged version is somehow limited:

* No wanpipe support
* No tdmcard support
* No iLBC nor AMR codecs

Nightly builds for debian stable, testing and unstable is available on our debian repository.
Add the following to your /etc/apt/sources.list:

```sources.list

deb http://debian.ctm.ru/debian/ stable main non-free
deb-src http://debian.ctm.ru/debian/ stable main non-free
  ```

To import repository public key:
```sh
wget -O - http://debian.ctm.ru/debian/repository_key.asc | sudo apt-key add -
  ```
```ruby¬
  ··def foo¬
  ····puts 'bar'¬
  ··end¬
  ```
## master
This is my own working branch.
