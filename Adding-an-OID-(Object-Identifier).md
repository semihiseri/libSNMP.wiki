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

H: |1.3 |.6  |.1  |.4  |.1  |.23718          |.3  |.1
---|----|----|----|----|----|----------------|----|----
R: |0x2b|0x06|0x01|0x04|0x01|0x81, 0xb9, 0x26|0x03|0x01

### First Step: Convert 1.3. part
Probably all OIDs used with SNMP starts with 1.3. In ancient times people have, apparently, decided that reducing 2 bytes into 1 is a clever idea. So, they replaced it with 0x2b in hexadecimal. This is a simple step, just look at the above examples to see how it works.

### Second Step: Convert numbers smaller than 127
This is also a simple step. Just keep the numbers same (and maybe convert it to hexadecimal, if you want to) before these numbers are kept as they are. Again, see the examples above to understand how it works.

### Third Step: Convert bigger numbers (i.e. numbers bigger than 127)
This step might be somewhat complicated but it's not difficult at all. Bigger numbers are divided into small (i.e. 7-bit) pieces and the most significant bit (8th bit) is used to tell if there is a following piece. Let's start with examples of 130 and 16700, both of which are in decimals.

    130 = 128 + 2 = (1)*128 + (2)

Now we have _0x01, 0x02_ following each other. But there is no information here to distinguish it from _1.2_. Here, 8th bit is used to give this distinction. For this, we add 128 (0x80) to all numbers except the last one.

    Raw format: 0x81, 0x02

Same goes for the 16700:

    16700 = 16384 + 256 + 60 = (1)*128*128 + (2)*128 + (60)

Now we have 0x01, 0x02, 0x3C. We add 0x80 to all except the last one and get:

    0x81, 0x82, 0x3C

That's all :) After converting your human-readable OID into raw format, all you have to do is to take a note of the raw length of the OID. It will be useful in the following step.

### Step 4: Add your OID
This is the last step. Now put your raw OID into an unsigned char array and call the addObject method.

    unsigned char oid[] = {0x2b, 0x06, 0x01, 0x04, 0x01, 0x81, 0xb9, 0x26, 0x03, 0x01};
    int oidLen = 10; // because the array above has 10 items in it

    float content = 12.345; // This is the content of your object

    kedi.addObject(oid, oidLen, FLOAT, &content); 

FLOAT is the type of content. Supported types are the following:
* INTEGER : for representing integer numbers
* STRING : human readable string
* OCTSTRING : OCTET string
* COUNTER : this is pretty much the same as INTEGER
* TICK : this is also pretty much the same as INTEGER
* FLOAT : this is a partially implemented feature. Instead of sending floating point numbers as they are, it simply multiplies them by 100 and sends an integer. I choose the short path because it was easier to implement.

That's all!

P.S. Maximum number of OIDs can be set in settings.h file. Keep in mind that the default 7 OIDs also take some space.