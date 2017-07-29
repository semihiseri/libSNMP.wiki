Some OIDs are already added when you first create a snmpAgent object. These OIDs are;
* 1.3.6.1.2.1.1.3.0 : sysUpTime
* 1.3.6.1.6.3.15.1.1.1.0 : usmStatsUnsupportedSecLevels
* 1.3.6.1.6.3.15.1.1.2.0 : usmStatsNotInTimeWindows
* 1.3.6.1.6.3.15.1.1.3.0 : usmStatsUnknownUserNames
* 1.3.6.1.6.3.15.1.1.4.0 : usmStatsUnknownEngineIDs
* 1.3.6.1.6.3.15.1.1.5.0 : usmStatsWrongDigests
* 1.3.6.1.6.3.15.1.1.6.0 : usmStatsDecryptionErrors

## How to add your own OID?
To keep the code simple, libSNMP does not use human readable OID format (as shown above). In order to add a new OID, you should convert it into its raw format. This is a fairly simple process.

Here are some examples on which you can study. H stands for human-readable and R stands for raw.

H: |1.3 |.6  |.1  |.2  |.1  |.1  |.3  |.0
---|----|----|----|----|----|----|----|----
R: |0x2b|0x06|0x01|0x02|0x01|0x01|0x03|0x00

H: |1.3 |.6  |.1  |.6  |.3  |.15 |.1  |.1  |.1  |.0
---|----|----|----|----|----|----|----|----|----|----
R: |0x2b|0x06|0x01|0x06|0x03|0x0f|0x01|0x01|0x01|0x00

H: |1.3 |.6  |.1  |.4  |.1  |.kedikedi |.38 |.3  |.1
---|----|----|----|----|----|----------|----|----|----
R: |0x2b|0x06|0x01|0x04|0x01|0x81, 0xb9|0x26|0x03|0x01

### First Step: Convert 1.3. part
Probably all OIDs used with SNMP starts with 1.3. In ancient times people have, apparently, decided that reducing 2 bytes into 1 is a clever idea. So, they replaced it with 0x2b in hexadecimal. This is a simple step, just see the above examples.