Welcome to the TaMM wiki!

**Even though the program currently has a purely German user interface, it is planned to be internationalized in the future. For this reason, the developer documentation is created in English with the help of Google Translate.**

# Goals and boundaries

The duty of this task management is to record and monitor individual appointments or periodic appointments. It is not the aim of this program to replace a document management or workflow system. In a document management system, the focus is on the documents and optional dates are assigned. In a workflow system, there is generally not just one appointment, but it is usually a complete process chain.

# Realization

The system should remain small and handy so that it can be installed and administered without major training. The first version was created for the desktop browser, but another goal is to make it work on mobile devices as well. There are also plans to internationalize it at a later date. For this reason, the developer documentation is in English.
Since it should remain a simple system, the use of complex frameworks - especially on the JavaScript side - was avoided. These tend to be discontinued after a few years or receive incompatible updates. This can lead to significant maintenance costs in the future. Current html and css are so powerful that you can create a proper user interface in a manageable amount of time if you do without any fashionable bells and whistles.
To ensure easy installation, care was taken to ensure that the system sets up all database structures itself when it is first started. Updates automatically make the necessary extensions with additional tables or columns. All you need for installation is an application server, e.g. a Tomcat, and a PostgreSql database.

# Content
[Developer Information](https://github.com/Matthias-Thiele/TaMM/wiki/Developer-information)

[Privacy and security](https://github.com/Matthias-Thiele/TaMM/wiki/Privacy-and-security)