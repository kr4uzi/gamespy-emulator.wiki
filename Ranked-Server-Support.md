The ranked (dedicated) server seems to rely on the python/stats/providerID.sec file.
For proper analyzing this a decompilation of the dedicated server file was required, this relies on the MSVCP71.dll which means that Visual Studio 2003 .NET was used for compliation.

While decompiling can be done using tools like Ghidra or IDA Free, getting hands on the header file turned out to be tricky.
In the end I installed Visual Studio 2003 .NET on a Windows 7 virtual machine, with the files from archive.org:\
https://archive.org/details/microsoft-visual-studio-.-net-2003-prerequisites \
https://archive.org/details/microsoft-visual-studio-.-net-2003-professional-disc-1 \
https://archive.org/details/microsoft-visual-studio-.-net-2003-professional-disc-2 \
Product Key is in the comments of the page above. When it asks about installation of some IIS related tools i simply hit skip.

This will let you grab the header files with which Battlefield 2 was compiled.