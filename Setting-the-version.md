libSNMP supports both SNMP v2c and SNMP v3 but not both at the same time. So, you are expected to select a version by calling setVersion() method.

    kedi.setVersion(2); // sets version to v2c

or;

    kedi.setVersion(3); // sets version to v3

Please note that receiving a v2c message while the version is set to 3 or vice versa can cause hanging. This is a known feature (it's not hidden, therefore it's not a bug)

Default version can be set in settings.h file.