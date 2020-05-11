= Development is no longer active. =
For those interested in working on a free software chess server, I highly recommend [[https://github.com/ornicar/lila]], which runs http://lichess.org/.

==FatICS==
FatICS is free software designed to clone and improve upon [[http://www.freechess.org|FICS]], the Free Internet Chess Server.  It is written in [[http://www.python.org/|Python]] 2.7 using the [[http://twistedmatrix.com/|Twisted]] framework.

===Why rewrite the server?===
>>//"It is my purpose to break the control that a small group that has been enforcing over the internet chess community for the past few years. The problem has been that the source code to ICS has been tightly controlled. I believe that it should be replaced by a system of network chess that is more free and open."//  -- Richard V. Nash,  [[https://groups.google.com/d/msg/rec.games.chess/nMIOnaiNAZg/_c_jHt9API8J|Announcing The FICS]], April 11, 1994

I love FICS. Its community makes it a great place to play online. However, for many years development of the server has been virtually halted. As a result FICS has fallen behind other servers in popularity, features, and security. I believe this stagnation is a direct result of the closed, proprietary nature of nature of the FICS code.

====Freedom is a feature====
The original ICS (Internet Chess Server), created 1992 by Michael Moore, was [[https://en.wikipedia.org/wiki/Free_and_open_source_software|free and open source software]]. In 1995 the server code was effectively made proprietary to start a commercial server, ICC. In response, a group of players founded FICS, with the specific goals of ensuring a free place to play and open development of the code.

Ironically, the bitter split with ICC, and more generally the possibility of code being used by a rival server, have been used as a justification to make the FICS code closed and proprietary as well. That is unfortunate, because FICS's roots are in free software, and FICS would not exist without it.

FatICS uses a license designed to ensure that it can never be made proprietary; however, even if someone were to find a loophole in the license, and use the code to start a proprietary server, I believe the benefits of a free software server would far outweigh any negative effects of increased competition. Thus I consider freedom to be the most important feature of FatICS.

====Other new features====
Here are some examples of how FatICS improves on or will improve on the existing code:
* Security:
**It is possible to encrypt connections, so passwords and conversations are not sent in plain text
**Longer passwords are allowed, and they are secured by a stronger hash
* Internationalization: full support for international characters, even with timeseal
* Timeseal (in progress): there should be better lag detection, as well as much faster detection of player disconnects
* More channels; you can own your own channel and kick out players you didn't invite
* Interface: It is important for there to be a web interface, like other servers have, preferably HTML5 (in progress). Mobile support needs to be improved.

===Progress===
**New:** A graphical representation the features FatICS has implemented so far: [[http://wmahan.bitbucket.org/matrix.html|FatICS Progress Matrix]] (link updated)

===Testing===
A test server is available.  Here are some ways to connect:
* point your favorite FICS client to **test.fatics.org port 5000** (please note the new address). For more information about which clients work, see [[Client support]]
* Jin applet (currently disabled due to lack of a server)
* [[https://www.bitbucket.org/wmahan/mater|Mater]] experimental HTML5 interface

===License===
FatICS is licensed under the [[http://www.gnu.org/licenses/agpl-3.0.html|GNU Affero General Public License]] (AGPL) v3 or later to ensure that the code always remains free to use and improve. No code from the original FICS is used.

===FAQ ===
I started on a [[FAQ]]; to be expanded.

===Features===
====What works so far====
* Usernames and passwords; logging in
* Playing games (mates, draws, resigning, etc.) using the console or an interface
* Normal chess, crazyhouse, chess960, suicide, and bughouse
* Whispering and kibitzing
* Observing and following
* Ratings using [[http://math.bu.edu/people/mg/glicko/glicko2.doc/example.html|Glicko 2]], an extension of the Glicko system that original FICS uses
* Private tells, channel tells, shouting
* Finger notes
* Full support for international characters through the magic of [[http://en.wikipedia.org/wiki/UTF-8|UTF-8]]
* [[Timeseal]] support.  The server understands both original FICS timeseal and a new "zipseal" protocol wmahan designed with support for international characters, compression, and lag detection/ping.
* Support for changing the language of server messages on the fly
* Unlimited censor and noplay lists
* Aliases -- server and user
* Separate ratings for each variant in lightning, blitz, standard, and a new slow time control
* for [[admin]]s: basic functions like announcements, nuking players, news, comments, and setting passwords and ratings; new features like unlimited aliases, a playban list and filtering IPs by CIDR
* Basic user vars
* Login and idle timeouts
* Messages
* Block mode for interface and bot authors
* Formulas
* A bot to help users on the original FICS create an account on the new server
* Sending email
* History
* Various [[clocks]]: untimed, Fischer increment (used by original FICS), Bronstein increment, hourglass, traditional overtime (used by [[http://www.fide.com/fide/handbook.html?id=39&view=category|FIDE]])
* Seeking
* Basic examining, making moves, and mexamine
* New [[channel]] features
* Basic adjourned games (needs more testing; bughouse not supported)
* User login/logout logs
* Word wrap
* [[Time|Time zones]]
* A comprehensive [[Tests|test suite]], to ensure existing features continue to work as the server evolves
* Unique help file documentation system
* % of life online
* Paging of long server output using "next"

====What doesn't====
* Some admin commands
* Journals
* Various other commands like statistics, best
* Many variants
* Examining variants
* bsetup mode
* Many formula vars
* Some user vars
* Tourney mode and related features
* Takebacks
* Getgame
* Estimated and provisional rating markers
* Active/inactive ratings
* Simuls
* Blind accounts
* Board styles other than 1 and 12
* Rate-limiting of communications
* Web interfaces to create an account and reset passwords
* Renaming users

====Possible new features====
* Enhanced lag and disconnection detection
* Rating pools -- I would like to have at least lightning, lightning-no-premove, and blitz pools
* [[Translations]] -- this should probably wait till server development stabilizes
* Correspondence chess
* WatchBot-style storage of comments during games
* Advanced channel commands -- allow ordinary users to manage channels above 1024, à la channelbot (partially done)
* Ability for users to set a country flag to be displayed by clients
* An "onotify" list to see when observers join and depart
* A "nopartner" list for bug players
* Saving comments in examined games
* Executing multiple commands with a single alias -- perhaps a "multiset" command would be enough
* Examining variations
* Bot-less tournament system (in-server)
* Web interface to upload PGNs
* IPv6 support (should be straightforward once support is added in Twisted)
* Stored bughouse games, bughouse examining
* Multi-factor authentication would be the bee's knees

===Differences from the original FICS ===
I'm trying to maintain a fairly comprehensive list of [[Differences from original FICS]], as well as [[Errors in FICS documentation]].

===Other caveats===
* The server hasn't been tested on a scale larger than a few users
* Everything so far was written by one person

===Credit===
FatICS is written primarily by Wil Mahan.  Thanks to:
* [[https://bitbucket.org/vilarion|Andreas Grob]]: admin command logging
* Ryan Delaney: database design comments and improvements
* [[https://bitbucket.org/gbtami|Bajusz Tamás]]: block mode support
* [[https://bitbucket.org/ilknight/|ilknight]]: programming, testing, and documentation
* [[https://bitbucket.org/ichung|Istvan Chung]]: suicide support, takebacks
* johnthegreat, Bronco Wideswinger, Funkmaus, xombie, smallblackcat, Funkmaus, mrundersun: testing


====Third-party code====
I wrote most of the server myself, but in a few places I used [[third-party code]] available under a compatible license.

=== Other chess servers ===
If you don't like this one, there are plenty of others to choose from:
* FICS was originally written by Richard V. Nash, Michael D. Moore, and others. The original code was [[ftp://ftp.freechess.org/pub/chess/Unix/|free]] but newer versions are available only to server admins; as far as I know it is seldom changed anymore.
* ICC was originally based on a fork of the Nash-Moore server from the mid-1990s. It's not free software.
* [[http://chess.samba.org/|Lasker]] was an effort by Tridge of Samba fame to
modernize the last open-source version of FICS.  Last updated in 2002. Licensed
under the GPL version 2 or later.
* [[http://www.nongnu.org/xadrez/|xadrez]] was an attempt at a completely new
server written in C++.  There is an overview paper on the site with some
interesting ideas.  Last updated in 2002.
* [[http://www.unix-ag.uni-kl.de/~chess/sources/server/|GICS]] appears
to be a fork of the original FICS source with a few interesting
features like the IIC (inter-ICS communication) protocol. Last activity in 2004.
* [[http://chessd.sourceforge.net/index-en.html|chessd]] "This project is an effort to unify, correct and expand older, abandoned servers such as fics, gics and lasker." Includes an attempt at a rewrite based on XMPP and BOSH. (Perhaps
//chessd// is a confusing name because it is also the name of the binary used by the "lasker" and related servers.) Last known activity: 2006.
* [[http://sourceforge.net/projects/freeics/|freeics]] is another
attempt to create an open-source server. It looks like the only download
available is the source code to mamer.
* [[http://code.google.com/p/chaturanga/source/list|Chaturanga]] "is an open-source chess server providing interfaces for a number of clients and support for XML-RPC in order to facilitate quick development of new client applications." Last updated in 2007.
* [[http://code.google.com/p/bics-chess/|BICS]] builds on lasker and
focuses on "FR bug, bronstein time control, etc.". Licensed under GPLv3.
* [[http://home.hccnet.nl/h.g.muller/XQ.html|Capablanca]] by HG Muller is an "Internet Chess Server supporting Chess variants (based on Lasker-2.2.3)" ([[http://hgm.nubati.net/cgi-bin/gitweb.cgi|git repo]])
* [[http://metajack.im/2008/11/25/chesspark-design-details-part-3-game-design/|Chesspark]], which has since become chess.com, is a successful server based on XMPP. I found the design to be very interesting, albeit quite different from mine. (Apparently it's also based on Twisted, but the similarities end there.)  Unfortunately it's not free software.
* [[http://code.google.com/p/morphy-chess-server/|Morphy]] is a
rewrite in Java by cday and johnthegreat.
* [[http://en.lichess.org/|lichess]] is an impressive free software project with a nice web interface.

Know any others? Please help add to the list.

=== External links ===
 * [[http://mekk.waw.pl/mk/eng/chess/art/ideas_fics|Mekk's FICS enhancements - ideas for discussion]] gave me some ideas
* [[http://www.freechess.org/Help/HelpFiles/new_features.html|FICS Help: new_features]] has some interesting historical info
* [[http://members.cox.net/cpetroff/FICS/|History of the ICS]], written and maintained by Chris Petroff, describes the evolution of the server
* [[http://www.knighttour.org/|knighttour's Chess Links Page]] includes a perspective on the history of FICS (seems dead; here's an [[http://web.archive.org/web/20080505040723/http://www.knighttour.org/|archive]])
* [[http://www.ficsgames.org|FICSgames.org]] is an invaluable source of testing data as well as a generally impressive technical achievement; props to Ludens and seberg.
* [[http://www.edcollins.com/chess/fics-icc.htm|A Short History of FICS and ICC]] by Brad Stone
*[[http://www.glicko.net/glicko.html|Glicko]]: Glicko (used by original FICS), Glicko 2, and Glicko Boost rating systems
* [[http://www.thebugboard.net/messages/343/1022322c.html?1008293054|Fighting ratings abuse]]: post about bughouse ratings by Karl Juhnke on The Bug Board
* [[https://groups.google.com/d/msg/rec.games.chess/nMIOnaiNAZg/_c_jHt9API8J|Original FICS announcement]] by Richard V. Nash on April 11, 1994

