To install:

1) Unzip the zip file (ODP.NET_Managed_ODAC122cR1.zip) to a temporary location
2) Open a cmd line as Admin on the MIM server and navigate to that folder
3) launch the following command: install_odpm.bat <target folder to install to> x64 true (Ex: install_odpm.bat d:\ODAC x64 true

x64 indicates the architecture
true indicates whether to install in GAC or not

4) copy from the <install dir>\network\admin\samples folder the sqlnet.ora and the tnsnames.ora files and put them in the <install dir>\network\admin folder
5) modify the tnsnames.ora file to point to your oracle database (a sample tnsnames.ora has been uploaded)

And voilà your script should be able to connect to the Oracle database




