## DOWNLOAD TOOL
1. If you did not done it already download the latest release of this tool: ????????????? 
1. The zip downloaded contains the following files:
    * Readme
    * Agentbuilder archive
    * xxxxxx

1. Unzip K55.zip
1. Navigate into the "K55 Agent Responsiveness\scripts\common" directory

## USAGE
### SYNTAX

Syntax:

>   check_resp.pl {-s host} [-p port] {-u username} {-w userpass} {-n temsname} {-t agt type} [-l dir] [-o timeout] [-pr] [-h]\
>&nbsp;&nbsp;&nbsp;&nbsp;  -s  Protocol and Hostname or IP address of the SOAP HUB\
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   (e.g. HTTP://host, HTTP://10.12.33.123). Only HTTP and HTTPS are supported..\
>&nbsp;&nbsp;&nbsp;&nbsp;  -p  Port of the SOAP HUB. (default is 1920)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -u  Soap user\
>&nbsp;&nbsp;&nbsp;&nbsp;  -w  Soap user pw\
>&nbsp;&nbsp;&nbsp;&nbsp;  -n  TEMS name you want to check agents on (RTEMS_01). \
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  If not set, selected agent type on all running TEMS is checked\
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      (by default all agents defined by the "-t" paramter are checked on all existing TEMS)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -t  Agent type (e.g "ux lz" (no default set)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -l  Log file home directory (Default is ITMHOME/logs)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -o  SQL Timeout value (default is 60 = 1min)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -pr Print results to STDOUT (not set by default)\
>&nbsp;&nbsp;&nbsp;&nbsp;  -h  Display help

### SAMPLE executions
* Verify all OS agent's health (nt ux lz)

      check_resp.pl -s http://hubtems -p 1920 -u sysadmin -t nt ux lz
* Verify all Log file agent's health (lo) and print results to STDOUT

      check_resp.pl -s localhost -p 1920 -u sysadmin -t lo -pr
* Verify all OS agent's health (nt ux lz) on a specific remote TEMS

      check_resp.pl -s localhost -u sysadmin -w sysadpw -t nt ux lz -pr -n REMOTE_TEMS01
* Verify all OS agent's health (nt ux lz) and indicate directory were output to save

      check_resp.pl -s localhost -u sysadmin -w sysadpw -t nt ux lz -l D:\IBM\scripts
* Verify all OS agent's health (nt ux lz) and set HUBs SOAP portnumber to use

      check_resp.pl -s https://10.23.144.213 -p 3661 -u sysadmin -w sysadpw -t ux lz -o 30

### SAMPLE output

..
...
...
