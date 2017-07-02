# Release planning
**0.4.0-beta**
* maintenance (libconfuse3, libldap)
* add fingerprint of keys to dto
a) md5 support only until OpenSSH 6.8
b) hex format until OpenSSH 6.8
c) base64 format and md5/sha256 from OpenSSH 6.8 on
* export effective user id to environment (OpenSSH 7.6)
* structured logging for audit purpose
a) common attributes for PAM and OpenSSH logs --> pid (PAM pid for auth/account different), fqdn machine, fqdn remote host, username
* change ldap schema to enable generation of PuTTY profiles from ldap
* usage of pam conversation function e.g. to query user for connection reason or enable 2fa / ticket checking