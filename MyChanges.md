Most notably differences from original code:

* Added debian packaging info.
* Applied [[patch #143|http://yate.null.ro/mantis/view.php?id=143]] - this is a live saver if you use OpenVox E1 card.
* Several E1 Q931 changes:
   * Added E1 inbound overlap-dialing (overlap sending) support.
   * Added User-to-user (UUS) messages decoding
* External module:
   * Updated Yate.pm perl module to support tcp-connected external modules and '%%<quit'.
   * External scripts can rename itself in 'handlers' chain ('scriptname' variable).
   * Added Array decoding to allow external modules to use databases ('dumparray' variable).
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
     [usage example](TransposeDbUsageExample)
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
* Several SIP SDP improvements:
   * FMTP support (required for some video phones)
   * Added support for more video codecs: H263-1998, VP8, VP9, H264 (for pass-through)
* Added [[lazyrec|http://yate.null.ro/mantis/view.php?id=68]] module.
* Message sniffer filter regexp matching will be inverted if it ends with '^' character.
* Sip features module: something presence-related **FIXME**

