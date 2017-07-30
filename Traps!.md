libSNMP also supports traps both for SNMP v2c and SNMP v3. When you want to send a trap, call trap functions! (pretty straightforward, huh?)

If you try to send SNMP v3 traps while SNMP version is set to v2c, or vice versa, it won't send anything. You should set the version accordingly before sending a trap.

### Traps with SNMP v2c

    kedi.sendTrapv2c(trapip, oid, oidLen, "communityString");
    kedi.sendTrapv2c(trapip, sysUpTime, 8, "public");

Here trapip is the IP address of the trap receiver. Traps are sent to default trap port, which is 162. sysUpTime is the OID in raw format and 8 is the length of the OID (see Adding OIDs section for more info). And finally "public" is the community string.

### Traps with SNMP v3

    kedi.sendTrapv3(trapip, oid, oidLen, "userName", authLevel, privLevel);
    kedi.sendTrapv3(trapip, sysUpTime, 8, "kedi", NOAUTH, NOPRIV);

This is quite similar to above example. But here userName is the user which will send the trap. Currently, no authentication and privacy is supported while sending traps. So, the other settings have no use :)