With SNMP v3 you can manage which user can access to which objects under which condition. This is a long process because you have to set permissions for every object for every user separately. So, you will have to write many lines of permission code.

An example line of code is given below.

    kedi.addPermission(oid, oidLen, (unsigned char*) "userName", userNameLen, authLevel);
    kedi.addPermission(sysUpTime, 8, (unsigned char*) "hede", 4, 3);

Here, kedi is the snmpAgent object. sysUpTime is the OID (in raw format) of which we want to modify the permissions. 8 is the length of the OID (see the "Adding OIDs" section for more info about raw format and OID length)

"hede" is the user name that will have access to the object. 4 is the length of username.

3 is the authentication level. The following levels are available:
* 0: no access
* 1: access always
* 2: access only when authenticated
* 3: access only when authenticated and private (privacy implies authentication already)