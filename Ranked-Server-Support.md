The ranked (dedicated) server seems to rely on the python/stats/providerID.sec file.
For proper analyzing this a decompilation of the dedicated server file was required, this relies on the MSVCP71.dll which means that Visual Studio 2003 .NET was used for compliation.

While decompiling can be done using tools like Ghidra or IDA Free, getting hands on the header file turned out to be tricky.
In the end I installed Visual Studio 2003 .NET on a Windows 7 virtual machine, for which some special steps needed to be followed:
https://learn.microsoft.com/en-us/iis/publish/frontpage-server-extensions/installing-the-frontpage-server-extensions-on-iis

Web Server (IIS) Role Services > Web Server > Common HTTP Features
* Static Content
* Default Document
* Directory Browsing
* HTTP Errors

Web Server (IIS) Role Services > Web Server > Application Development
* ISAPI Extensions
* ISAPI Filters

Web Server (IIS) Role Services > Web Server > Health and Diagnostics
* HTTP Logging
* Request Monitor

Web Server (IIS) Role Services > Web Server > Security
* Windows Authentication or Basic Authentication
* Request Filtering

Web Server (IIS) Role Services > Web Server > Performance
* Static Content Compression

Web Server (IIS) Role Services > Management Tools > IIS Management Console
* IIS 6 Management Compatibility
* IIS 6 Metabase Compatibility

Windows Process Activation Service
* Process Model