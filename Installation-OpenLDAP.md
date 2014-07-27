> $ pacman -S openldap  
> $ rm -f /etc/openldap/slapd.conf  
> $ mkdir '/var/lib/openldap/dc=ssh,dc=hq'  
> $ mv /var/lib/openldap/openldap-data/DB_CONFIG.example /var/lib/openldap/dc\=ssh\,dc\=hq/DB_CONFIG  
> $ rm -rf /var/lib/openldap/openldap-data/  
> $ mkdir /run/openldap  
> $ cat /etc/openldap/slapd.ldif  
>  
> \#############  
> \# cn=config #  
> \#############  
> dn: cn=config  
> objectClass: olcGlobal  
> cn: config  
> olcArgsFile: /run/openldap/slapd.args  
> olcPidFile: /run/openldap/slapd.pid  
> olcLogLevel: stats  
>  
> \#############  
> \# cn=module #  
> \#############  
>  
> \#############  
> \# cn=schema #  
> \#############  
> dn: cn=schema,cn=config  
> objectClass: olcSchemaConfig  
> cn: schema  
>  
> include: file:///etc/openldap/schema/core.ldif  
>  
> \################  
> \# olcBackend=x #  
> \################  
>  
> \#################  
> \# olcDatabase=x #  
> \#################  
>  
> \# olcDatabase=frontend  
> dn: olcDatabase=frontend,cn=config  
> objectClass: olcDatabaseConfig  
> olcDatabase: frontend  
>  
> \# olcDatabase=config  
> dn: olcDatabase=config,cn=config  
> objectClass: olcDatabaseConfig  
> olcDatabase: config  
> olcRootDN: cn=directory_manager,cn=config  
> olcRootPW: {SSHA}qmkWtIXexBkldOPs1JlAqD64u/3Wl4S4  
>  
> \# olcDatabase=hdb  
> dn: olcDatabase=hdb,cn=config  
> objectClass: olcDatabaseConfig  
> objectClass: olcHdbConfig  
> olcDatabase: hdb  
> olcSuffix: dc=ssh,dc=hq  
> olcRootDN: cn=directory_manager,dc=ssh,dc=hq  
> olcRootPW: {SSHA}qmkWtIXexBkldOPs1JlAqD64u/3Wl4S4  
> olcDbDirectory: /var/lib/openldap/dc=ssh,dc=hq  
> olcDbIndex: default eq  
> olcDbIndex: uid  
> olcDbIndex: objectclass pres,eq  
>  
> $ slapadd -l /etc/openldap/slapd.ldif -F /etc/openldap/slapd.d/ -n0  
> $ cat /usr/lib/systemd/system/slapd.service  
>  
> [Unit]  
> Description=OpenLDAP server daemon  
>  
> [Service]  
> Type=forking  
> ExecStart=/usr/bin/slapd  
>  
> [Install]  
> WantedBy=multi-user.target  
