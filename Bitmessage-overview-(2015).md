Here is brief overview of things which might be improved in Bitmessage as protocol, as messaging system and as community actual for the first half of 2015. More important and foremost topics go first.

NOTE: This list might be incomplete and not accurate in some senses.

#### Community

There is no simple solution for this issue, it's just a matter of fact: being rather popular right after appearing in 2012 and 2013, Bitmessage community started losing its activity in 2014-2015. People still write new Bitmessage libraries and services but not that extensively.

Main developer is also [spending much less time](https://github.com/Bitmessage/PyBitmessage/graphs/contributors) on Bitmessage/PyBitmessage development lately.

#### SHA-256 signatures

PyBitmessage have been using SHA-1 hashes of messages for signatures (ecdsa-with-SHA1 scheme) for a long run, but SHA-1 was [considered deprecated](https://en.wikipedia.org/wiki/SHA-1) by a lot of vendors, and so more trustworthy signature hashes should be used intead. Fortunately, PyBitmessage recently started the first phase of SHA-256 switching ([\[1\]](https://github.com/yann2192/pyelliptic/issues/32), [\[2\]](https://github.com/Bitmessage/PyBitmessage/pull/792)) so after an upgrade period we can start using it.

SHA-256 signatures support should be also added to all alternative Bitmessage implementations.

#### New node types

There are [some bugs](https://github.com/Bitmessage/PyBitmessage/issues/772) in PyBitmessage regarding how service bitfield of net_addr is stored and processed. In particular, currently it's almost impossible to introduce new node type, e.g. gateway or mobile node. This should be fixed.

#### PFS

Bitmessage protocol doesn't imply any perfect forward secrecy, i.e. if attacker stoles private keys of some Bitmessage address, it can read all past messages intended for this address. While PFS might be hard to implement for asynchronous protocol, there are already few proposals: [\[1\]](https://bitmessage.org/forum/index.php?topic=3259), [\[2\]](https://www.reddit.com/r/bitmessage/comments/2lueer/are_past_comms_secure_if_your_keys_are_stolen_no/).

This feature probably will require new protocol version and a lot of work, but would be a great step forward in terms of security.

#### POW

Bitmessage uses [Proof of Work](https://bitmessage.org/wiki/Proof_of_work) system to [prevent flooding](https://bitmessage.org/forum/index.php/topic,1592.msg2378.html#msg2378) the network.

>The difficulty of the proof‐of‐work should be proportional to the size of the message and should be set such that an average computer must expend an average of four minutes of work in order to send a typical message. [↗](https://bitmessage.org/bitmessage.pdf)

While this is one of the primary mechanisms, it leads to several disadvantages:
* Even on desktop such hard CPU load may be unpleasant to just send a message and may discourage users to do so; for mobile client spend a half of hour for typical response is simply irrealistic
* Attacker can either [own the botnet](https://www.reddit.com/r/bitmessage/comments/1t6v7a/are_there_alternatives_to_pow_to_prevent_spam/ce6ztb7) or [write an optimized hash cracker for GPU](https://bitmessage.org/forum/index.php?topic=1666) and still flood the network with a lot of objects

The problem with POW is what it should allow even weakest participant of the network to send the message, making the attack practical. There are several ways to solve this issue:
* Weak clients can use smaller TTL for the object
* Weak clients can use some POW calculation gateway, which in its own turn, can use e.g. CAPTCHA mechanism to prevent flood/spam
* Global POW can be lighten a bit and clients are encouraged to raise their own POW criteria if needed and add common network participants to the address book

First two variants might work for now, but in long run POW issue should be reconsidered because it may prevent Bitmessage to gain high adoption. There were a lot of proposals including the POW alternatives ([\[1\]](https://bitmessage.org/forum/index.php?topic=2861), [\[2\]](https://bitmessage.org/forum/index.php?topic=2959), [\[3\]](https://bitmessage.org/forum/index.php?topic=2979), [\[4\]](https://bitmessage.org/forum/index.php?topic=3259)), but no real progress was made.

#### Attachments

Currently Bitmessage reference client supports only two simple message formats (UTF-8 encoded body or subject + body), thus making it hard to send images or binary attachments (some people use Base64 for that). Protocol doesn't have any requirements on how messages are encoded so this could be easily implemented.

Some of message attachments/headers proposals: [\[1\]](https://bitmessage.org/forum/index.php?topic=1553), [\[2\]](https://bitmessage.org/forum/index.php?topic=2841), [\[3\]](https://bitmessage.org/forum/index.php?topic=3320).

#### GUI usability

Continuing the previous section, people often complain about reference client usability. There is [some progress](https://bitmessage.org/forum/index.php?topic=4278) on improving this but most of [feature requests](https://bitmessage.org/wiki/Feature_request_list) are still not addressed.

#### Streams

[Bitmessage whitepaper](https://bitmessage.org/bitmessage.pdf) proposes streams as a solution for scalability issues. After 3 years of protocol adoption still only one stream (1) exists but it seems to be that reference client already implements most of the functionality and only small heuristic fixes are required. [Here](http://bittext.ch/WL_8i8U_U6) is the explanation by main developer from the DevTalk mailing list.

There were alternatives to streams proposed at forum but streams should be good enough (high adoption, well described, already implemented).

#### Alternative implementations

There are a lot of [attempts](https://bitmessage.org/wiki/Developer_Reference) to create implementations of Bitmessage protocols in various languages and alternative clients but the sad fact is: almost all of them are either abandoned or incomplete. The reference client is still the only way to use Bitmessage at desktop and quite a few libraries are actually usable.

This is similar to community issue: we need to fix it but it's not that simple to attract new users and developers to community.

#### Non-hashed addresses

Currently in Bitmessage protocol version 3, Bitmessage address is formed by hashing the signing and encryption public keys and the sender needs to made a [getpubkey request](https://bitmessage.org/wiki/Protocol_specification#getpubkey) at first in order to encrypt the actual message for the recepient.

This might be not optimal because if network doesn't hold the recepient's pubkey (object was expired or for the first communication), the recepient needs to be online in order to impose its pubkey keys. It also creates an additional risk of deanonymization of recepient since it can't just receive message, it needs to send pubkey object at first.

There were at least four ([\[1\]](https://www.reddit.com/r/bitmessage/comments/1ay3kh/why_not_use_the_public_key_directly/), [\[2\]](https://www.reddit.com/r/bitmessage/comments/1kc03b/please_support_nonhashed_addresses), [\[3\]](https://bitmessage.org/forum/index.php?topic=4170), [\[4\]](https://www.reddit.com/r/bitmessage/comments/2kkyfj/bitmessage_lead_developer_requests_feedback_for/)) major discussions regarding non-hashed addresses and two main cons are:
* Non-hashed addresses are too long
* The cryptographers consider it to be bad practice to use the same keys for both encryption and signing (both keys can be encoded in address but then it's even longer)

Saying that, there is no strong disapproval against this improvement, someone just needs to implement it.

#### TLS

There is old outgoing [issue](https://github.com/Bitmessage/PyBitmessage/issues/264) for bringing enciphering of inter-node communicatons. Main developer [expressed](https://github.com/Bitmessage/PyBitmessage/issues/264#issuecomment-20543906) his approval of this feature but still no real progress was made. Several commenters [came](https://github.com/Bitmessage/PyBitmessage/issues/264#issuecomment-45957740) to conclusion that while this might improve overall security by providing protection against passive adversary, it still doesn't help in case of active attacker (MITM and Sybil attacks).

While E2E encryption in an open communication system is not a panacea, it's still worth implementing. For example, Bitmessage already contains protection mechanisms against passive collectors by encrypting the pubkey and broadcast data. If all traffic between nodes is encrypted, passive attacker also won't be able to know which objects were originated by the node.

#### Global adversary

Bitmessage doesn't protect anonymity of sender in case of global adversary (as well as [Tor](https://svn.torproject.org/svn/projects/design-paper/tor-design.html#subsec:threat-model) if you proxy Bitmessage through it).

However, if sender cooperates with attacker, recepient can also be deanonimized by the time of sending acknowledgmenet. [Whitepaper](https://bitmessage.org/bitmessage.pdf) proposes several solutions for this (section 7):
* Node can specify that it won't send acknowledgements by using appropriate pubkey feature flag
* Node can wrap acknowledgement data inside another message and send it to some other (presumably fair) person, thus remain above suspicion; this technic can also be used to hide sender of the message

This modes haven't yet been implemented in reference client, but worth to do to provide better anonymity for people who need it.

#### Safer curves

Bitmessage currently uses [secp256k1 curve](https://en.bitcoin.it/wiki/Secp256k1) (aka K-256) for ECDSA and ECIES operations (probably because of Bitcoin's high adoption of this curve), but some cryptographers [recommend](http://safecurves.cr.yp.to/) to use safer curves like Curve25519/Ed25519.

The current curve shouldn't lead to any critical issues as long as Bitcoin uses it, but we still may consider the switch because it should be relatively easy to do (depsite the upgrade period and compatibility breakage with old versions of protocol).

#### Audit

There was [attempt](https://www.reddit.com/r/bitmessage/comments/2n871i/kristov_atlas_bitmessage_security_audit/) to organize crowdfuning campaign to audit Bitmessage but the process hadn't left the discussion/organization stage. There also were a lot analyzes and discussions like [this](https://bitmessage.org/forum/index.php?topic=1666) at forum, reddit and github made by hobbyists. Probably just the fact of audit is not that important, Bitmessage's security certainly can be improved by maintaining the best practices and gaining popularity. Being popular and mature enough, it should eventually draw an experts attention.