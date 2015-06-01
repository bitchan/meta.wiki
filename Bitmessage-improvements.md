Here is brief list of things which might be improved in Bitmessage as protocol, as messaging system and as community. More important topics go first.

NOTE: This list might be incomplete, outdated or not accurate in some senses.

#### Community

There is no simple solution for this issue, it's just a matter of fact: being rather popular right after appearing in 2012 and 2013, Bitmessage community started losing its activity in 2014-2015. People still write new Bitmessage libraries and services but not that extensively.

Main developer also [spend much less time](https://github.com/Bitmessage/PyBitmessage/graphs/contributors) on Bitmessage/PyBitmessage development.

#### SHA-256 signatures

#### Additional services

#### Better curves

#### PFS

#### Lighten POW

#### Streams

#### Alternative implementations

#### Non-hashed addresses

Currently in Bitmessage protocol version 3, Bitmessage address is formed by hashing the signing and encryption public keys and the sender needs to made a [getpubkey request](https://bitmessage.org/wiki/Protocol_specification#getpubkey) at first in order to encrypt the actual message for the recepient.

This might be not optimal because if network doesn't hold the recepient's pubkey (object was expired or for the first communication), the recepient needs to be online in order to impose its pubkey keys. It also creates an additional risk of deanonymization of recepient since it can't just receive message, it needs to send pubkey object at first.

#### Global adversary

#### TLS

There is old outgoing [issue](https://github.com/Bitmessage/PyBitmessage/issues/264) for bringing enciphering of inter-node communicatons. Main developer [expressed](https://github.com/Bitmessage/PyBitmessage/issues/264#issuecomment-20543906) his approval of this feature but still no real progress was made. Several commenters [came](https://github.com/Bitmessage/PyBitmessage/issues/264#issuecomment-45957740) to conclusion that while this might improve overall security by providing protection against passive adversary, it still doesn't help in case of active attacker (MITM and Sybil attacks).

While E2E encryption in an open communication system is not a panacea, it's still worth implementing. For example, Bitmessage already contains protection mechanisms against passive collectors by encrypting the pubkey and broadcast data. If all traffic between nodes is encrypted, passive attacker also won't be able know which objects were originated by the node.

#### Audit

There was [attempt](https://www.reddit.com/r/bitmessage/comments/2n871i/kristov_atlas_bitmessage_security_audit/) to organize crowdfuning campaign to audit Bitmessage but the process hadn't left the discussion/organization. There also were a lot analyzes and discussions like [this](https://bitmessage.org/forum/index.php?topic=1666) one at forum, reddit and github made by hobbyists. Probably just the fact of audit is not that important, Bitmessage's security certainly can be improved by maintaining the best practices and gaining popularity. Being popular and mature enough, it should eventually draw an experts attention.