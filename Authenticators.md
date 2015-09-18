This is a list of the known authenticators of CASino.

| Name         | Description | [Auth Token Login](https://github.com/rbCAS/CASino/wiki/Auth-Token-Login) supported |
|--------------|-------------|-------------|
| [ActiveRecord](https://github.com/rbCAS/casino-activerecord_authenticator) | Uses an SQL database to authenticate users. | Yes |
| [LDAP](https://github.com/rbCAS/casino-ldap_authenticator)                 | Uses an LDAP directory to authenticate users. | Yes |
| [Test](https://github.com/beezly/casino-test_authenticator)                | Allows user/password combinations where user = password, recommended for development. | No |
| [Static](https://github.com/rbCAS/CASino/blob/master/app/authenticators/casino/static_authenticator.rb)       | Allows configuring username and password in the configuration. | Yes |
| [Moped (mongodb)](https://github.com/digitalnatives/casino-moped_authenticator) | Uses MongoDB to authenticate users. | No |
| [SQLAuthlogic](https://github.com/ypcatify/casino-sql_authlogic_authenticator) | Provides mechanism to use SQLAuthlogic as an authenticator. | Yes |