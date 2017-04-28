Upgrading a complex and big system such as RAGE Analytics is quite a challenging effort because of the dependencies between multiple modules exchanging information with specific formats for specific versions of the modules, which may vary with a new release. Furthermore, the format of the flowing data is prone to change as we identify limitations of our initial design and new functionalities are required. 

For this reasons, since the data model of the traces and the data model of the modules (e.g. games, classes, sessions, players, etc.) may change between versions, it's important to be conscious about possible conflicts when upgrading the RAGE Analytics system.

The following docummentation aims to highlight the major area of interest (data models) that are subject to changes from our experience when new releases are made. Also, to guide the reader if a system upgrade is required to be conscious that there might be some breaking changes, and their consequences.

The main factor to consider when upgrading the RAGE Analytics system is the amount of data the old version has.
Depending on how much data the system that is going to be upgraded has we might need to do some major changes or not worry at all. We have layed out the three possible cases hierarchically.

### CASE 1 - Upgrading RAGE Analytics without data always works!

By the way, if you have a clean (but old version of RAGE Analytics) system install (without any data) and want to upgrade to the latest stable release in order to enjoy the latest features and bugfixes you are free to do it without any problems!

### CASE 2 - Upgrading RAGE without traces data!

This case is when we have deployed our RAGE Analytics instance and played with the dashboard but there hasn't been any clients sending data to the system (e.g. from the tracker clients).

This means that maybe some user accounts have been created with different roles (a developer, a teacher, and a student) and the developer might have played around in the system creating a new game