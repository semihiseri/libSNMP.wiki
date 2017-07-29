Community string is like a password that is used with SNMP v2c. It is not a very clever password though because it's visible over the network :)

To edit the community string of your snmpAgent object, just use the strcpy() function as follows

    strcpy(kedi.communityString, "kedikedi");

This line of code sets the community string for kedi object to "kedikedi"