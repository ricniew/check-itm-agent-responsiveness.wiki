[1. INSTALLATION](#1-installation)

[2. CONFIGURATION](#2-configuration)

[2.1 Initial Configuration](#21-initial-configuration)

[2.2 Advanced configuration](#22-advanced-configuration)

[3 CUSTOMIZATION ](#3-customization)

[3.1 Situations](#31-situations)

[3.2 Workspaces](#32-workspaces)

[4. CONSIDERATIONS](#4-considerations)

[4.1 Interpreting results](#41-interpreting-results)

[4.2 Run time](#42-run-time)

[5. TROUBLESHOOTING and files created](#5-troubleshooting-and-files-created)


## 1. INSTALLATION

1. If you did not done it already [download](http://adsf) the latest release of this tool.
1. The zip downloaded contains the following files:
    * Readme
    * Agentbuilder archive
    * xxxxxx

1. Unzip K55.zip
1. Navigate into the "K55 Agent Responsiveness\scripts\common" directory


## 2. CONFIGURATION

### 2.1 Initial Configuration

???????

### 2.2 Advanced configuration]

???????

## 3 CUSTOMIZATION

### 3.1 Situations

?????

### 3.2 Workspaces

????

## 4. CONSIDERATIONS

????

### 4.1 Interpreting results

????

### 4.2 Run time

????

## 5. TROUBLESHOOTING and files created

The files created are:

| File        | Description |
| ----------- | ----------- |
| LOGDIR/checkresp.messages-0.log | Procedure message flow |
| LOGDIR/checkresp.messages-1.log | Procedure message flow previous run|
| LOGDIR/checkresp.summary.log | Summary results |
| LOGDIR/logs/checkresp.responsive.log | List of responsive agents| 
| LOGDIR/logs/checkresp.notresponsive.log | List of not-responsive agents|  

Check logs or run the procedure with "-pr" argument (messages are written to STDOUT) and check procedure flow and any PERL errors reported.
