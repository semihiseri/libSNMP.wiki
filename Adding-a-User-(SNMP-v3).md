SNMP v3 has user based authentication and encryption mechanism. For that reason, in order to use SNMP v3, one should define users. This is simple!

    kedi.addUser("semih", auth_type, priv_type, auth_pass, priv_pass);

Here, auth_type can be one of the following

* NOAUTH
* SHA
* MD5

and priv_type can be one of the following

* NOPRIV
* DES
* AES (This will not work, though. Because it's not implemented)

and for the passwords, you can use some strings. If you have selected NOAUTH or NOPRIV and therefore you have no passwords, you can just put a NULL instead of a password.

Please note that you have to define an authentication algorithm and some password if you have selected any privacy algorithms. It is not allowed to have no authentication when privacy is enabled.

P.S. Maximum number of users can be set in settings.h file.