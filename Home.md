# Release planning
**0.4.0-beta**
* maintenance (libconfuse3, libldap)
* add fingerprint of keys to dto  
a) md5 support in hex format only until OpenSSH 6.8  
b) base64 format for sha256 from OpenSSH 6.8 on, md5 still hex format  
* export real user id to environment in open_session() (OpenSSH 7.6)
* log <fingerprint, uid> mappings so audit of OpenSSH logs becomes possible
* change ldap schema to enable generation of PuTTY profiles from ldap
* create docker environment with autdit logging within database

**Backlog**
* usage of pam conversation function e.g. to query user for connection reason or enable 2fa / ticket checking
* enable monitoring of commands
* ECDSA support (https://tools.ietf.org/html/rfc5480, https://tools.ietf.org/html/rfc5656, https://www.openssh.com/txt/release-5.7)
