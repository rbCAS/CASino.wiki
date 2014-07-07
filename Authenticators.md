This is a list of the known authenticators of CASino.

| Name         | Description |
|--------------|-------------|
| [ActiveRecord](https://github.com/rbCAS/casino-activerecord_authenticator) | Uses an SQL database to authenticate users. |
| [LDAP](https://github.com/rbCAS/casino-ldap_authenticator)                 | Uses an LDAP directory to authenticate users. |
| [Test](https://github.com/beezly/casino-test_authenticator)                | Allows user/password combinations where user = password, recommended for development. |
| [Static](https://github.com/rbCAS/CASino/blob/master/app/authenticators/casino/static_authenticator.rb)       | Allows configuring username and password in the configuration. |
| [Moped (mongodb)](https://github.com/digitalnatives/casino-moped_authenticator) | Uses MongoDB to authenticate users. |