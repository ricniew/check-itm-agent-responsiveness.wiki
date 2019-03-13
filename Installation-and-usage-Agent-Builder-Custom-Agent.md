[1. INSTALLATION](#1-installation)

[2. CONFIGURATION](#2-configuration)

[2.1 Initial Configuration](#21-initial-configuration)

[2.2 Advanced configuration](#22-advanced-configuration)

[3 CUSTOMIZATION ](#3-customization)

[3.1 Situations](#31-situations)

[3.2 Attributes](#32-attributes)

[3.3 Workspaces](#33-workspaces)

[4. RUNTIME](#4-runtime)

[5. TROUBLESHOOTING and files created](#5-troubleshooting-and-files-created)


## 1. INSTALLATION
1.If you did not done it already [download](https://github.com/ricniew/check-itm-agent-responsiveness/releases) the latest Source code zip/tar.gz (check-itm-agent-responsiveness-01.21.zip/tar.gz) release of this tool.
1. The zip downloaded contains the following files:
    * Readme: **README.md**
    * Agentbuilder Custom Agent install packages **smai-agent_responsiveness-[version].[zip,tgz]**
    * Agentbuilder project **K55.01.21.00.00.zip**
1. Unpack archive
    * Windows: Use your favorite file archiver (for example 7zip) to unpack file _smai-agent_responsiveness-[version].zip_, for example 

        `"C:\Program Files\7-Zip\7z.exe" `**x**` C:\transfer\smai-agent_responsiveness-01.21.00.00.zip` 

        or simply use the built in _Extract_ Windows utility in File Explorer
    * Unix/Linux: Use `tar -xvf smai-agent_responsiveness-[version].tgz` (depending of your tar command version you may need to uncompress it using _gunzip_)
1. Navigate into the "../K55 Agent Responsiveness/" and install the K55 custom agent using `InstallIraAgent.[bat,sh] itm_home_location`. Details can be found here https://www.ibm.com/support/knowledgecenter/en/SSTFXA_6.3.0.2/com.ibm.itm.doc_6.3/builder/ab_agent_install.htm


## 2. CONFIGURATION

### 2.1 Initial Configuration

It is recommended to create a Subnode configuration for **each existing TEMS** (RTEMS1, RTEMS2,...). Subnodes are handled in parallel (script started per Subnode) in different threads. That way you can reduce the time it takes to check your entire environment. 

Agent can be configured either using cmd line (itmcmd config) or the GUI based configuration (itmcmd manage)

**UNIX/Linux: Configure using CMD line:**

To configure the agent, run:

    >/opt/IBM/ITM/bin/itmcmd config -A 55
To start the agent, run:

    >/opt/IBM/ITM/bin/itmcmd agent start 55
To stop the agent, run:

    >/opt/IBM/ITM/bin/itmcmd agent stop 55


<u>Sample configuration run:</u>
<br> `/opt/IBM/ITM/bin/`**itmcmd config -A 55**
<br> `Agent configuration started...`
<br> `Edit "Monitoring Agent for Agent Responsiveness" settings? [ 1=Yes, 2=No ] (default is: 1): `**1**
<br> ` `
<br> `MyGlobalConfig :`
<br> `Generell settings`
<br> ` `
<br> `HUB TEMS hostname or IP address`
<br> `hubhost (default is: itm63s113): `**itm63s113**
<br> `HUB TEMS SOAP port (defaults are HTTP:1920 HTTPS:3661)`
<br> `soapport (default is: 1920):`**1920**
<br> `Agent's Log Directory where files should be saved (for example /opt/IBM/ITM/logs)`
<br> `logdir (default is: /opt/IBM/ITM/logs): `**/opt/IBM/ITM/logs**
<br> `ITM user allowed to run SOAP queries`
<br> `user (default is: sysadmin): `**sysadmin**
<br> `ITM user's password`
<br> `Enter password (default is: ***): `**mypass** 
<br> `Re-type : password (default is: ***): `**mypass** 
<br> ` ` 
<br> `ResponsivenessNode : `
<br> `A unique name of the Sub Node. Should be equal to the TEMS Node id (TEMS Name). Alternatively TEMS hostname could be used.`
<br> ` ` 
<br> `'ResponsivenessNode' settings:  ResponsivenessNode=null `
<br> `Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): `**1**
<br> `ResponsivenessNode (default is: ): `**HUB_TEMSLAB**
<br> `TEMS Name must be equal to the Tivoli Managing Server Node Id (CMS_NODEID variable)`
<br> `TEMS Node ID (default is: ): `**HUB_TEMSLAB**
<br> `Agent type a responsive check should be performed for (for example: lz nt ux)`
<br> `Agent Type (default is: ): `**lz nt**
<br> ` `
<br> `'ResponsivenessNode' settings:  ResponsivenessNode=null `
<br> `Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): `**1**
<br> `ResponsivenessNode (default is: ): `**REMOTE1_LAB**
<br> `TEMS Name must be equal to the Tivoli Managing Server Node Id (CMS_NODEID variable)`
<br> `TEMS Node ID (default is: ): `**REMOTE1_LAB**
<br> `Agent type a responsive check should be performed for (for example: lz nt ux)`
<br> `Agent Type (default is: ): `**lz nt**
<br> ` `
<br> `'ResponsivenessNode' settings:  ResponsivenessNode=null `
<br> `Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): `**enter**
<br> ` `
<br> `Will this agent connect to a TEMS? [1=YES, 2=NO] (Default is: 1): `**enter**
<br> `Network Protocol [ip, sna, ip.pipe, ip.spipe, ip6, ip6.pipe or ip6.spipe] (Default is: ip.pipe): `**ip.spipe**
<br> `  Now choose the next protocol from one of these: `
<br> `     - ip`
<br> `     - sna`
<br> `     - ip.spipe`
<br> `     - ip6`
<br> `     - ip6.pipe`
<br> `     - ip6.spipe`
<br> `     - 0 for none`                                                               
<br> `Network Protocol 2 (Default is: 0): `**enter**
<br> `TEMS Host Name for IPv4 (Default is: localhost): `**sles1164**
<br> `IP.PIPE Port Number (Default is: 1918): `**3661**
<br> `Enter name of KDC_PARTITION (Default is: null): `**enter**
<br> ` `
<br> `Configure connection for a secondary TEMS? [1=YES, 2=NO] (Default is: 2): `**enter**
<br> `Enter Optional Primary Network Name or 0 for "none" (Default is: 0): `**enter**
<br> `Disable HTTP? [1=YES, 2=NO] (Default is: 2): `**enter**
<br> `Agent configuration completed...`
    
<br> 

**Configure using GUI:**

<u>WINDOWS:</u>
1. Run MTEMS tool and select K55 agent to configure

    ![image1MTEMS](https://user-images.githubusercontent.com/22491423/54271138-3d1e3b80-4581-11e9-92df-0f8a33add8f2.png)

1. Set TEMS connection

    ![image2MTEMS](https://user-images.githubusercontent.com/22491423/54271024-f9c3cd00-4580-11e9-8e62-5fd28e4b8a20.png)

1. Insert values required and click **next**

    ![image3MTEMS](https://user-images.githubusercontent.com/22491423/54267127-fc222900-4578-11e9-9949-0840b9ad0d0d.png)

1. Configure your sub node settings click **OK**. Note: Best practice is to use "ResponisvenessNode" equal to "TEMS Node ID"
    ![image4MTEMS](https://user-images.githubusercontent.com/22491423/54266769-55d62380-4578-11e9-880b-ed1e92ce2466.png)


<u>UNIX/LINUX:</u>
1. Run ITMHOME/bin/itmcmd manage &

1. Select configure

    ![guiconfig1](https://user-images.githubusercontent.com/22491423/52478831-d46d2900-2ba6-11e9-83b0-6a5562af9750.png)

1. Insert values required and click **next**

    ![guiconfig2](https://user-images.githubusercontent.com/22491423/52478755-a982d500-2ba6-11e9-9f00-664b640b1d68.png)

1. Configure your sub node settings click **OK**. Note: Best practice is to use "ResponisvenessNode" equal to "TEMS Node ID"

    ![guiconfig3](https://user-images.githubusercontent.com/22491423/52478613-38432200-2ba6-11e9-9d64-9e68d1b86dde.png)

1. Configure TEMS connection and click **OK**. Note: Best practice is to use "ResponisvenessNode" equal to "TEMS Node ID"

    ![guiconfig4](https://user-images.githubusercontent.com/22491423/52478531-ee5a3c00-2ba5-11e9-9f6a-c8273e502d19.png)

### 2.2 Advanced configuration]

There is a list of environment variables for the Agent Builder. Those variables control the behavior of the agent at run time. Please see Knowledge Center for Details: [List of environment variables](https://www.ibm.com/support/knowledgecenter/en/SSMKFH/com.ibm.apmaas.doc/builder/ab_ts_env_variables.htm)

This Custom AB Agent is using the Script Provider as main data collection source. And it is configured to run the script every 5min. Therefore following is set by default for **this** Agent (time values e.g. "300" in seconds):

    CDP_DP_CACHE_TTL=300
    CDP_DP_SCRIPT_TIMEOUT=300
    CDP_DP_THREAD_POOL_SIZE=15
    CDP_DP_REFRESH_INTERVAL=300
    CDP_DP_IMPATIENT_COLLECTOR_TIMEOUT=10
    CDP_DP_INITIAL_COLLECTION_DELAY=5

You may change it if your require a different interval, for example change from 5min (300) to 15min (900) if you want  to run the script every 15min. To do so, files below needs to be modified and agent needs to be restarted:

<u>Linux/Unix</u>: ITMHOME/config/55.ini, for example `/opt/IBM/ITM/config/55.ini`

<u>Windows</u>: ITMHOME\tmaitm6\K55ENV, for example `c:\IBM\ITM\tmaitm6\K55ENV`



## 3 CUSTOMIZATION

### 3.1 Situations

<u> **Considerations**<u> 

The Tivoli Enterprise Portal view for the not-responsive agents (Navigator item "Responsiveness") is the following.

![sampleRpt](https://user-images.githubusercontent.com/22491423/54207156-f88b9500-44d9-11e9-800f-fb00d2a815d4.png)
 
**Where:**

&nbsp;&nbsp;&nbsp;&nbsp;ManagedSystemName  = _Managed System Name_

&nbsp;&nbsp;&nbsp;&nbsp;ProductCode        = _Product Code_

&nbsp;&nbsp;&nbsp;&nbsp;StatusB            = _Status Before Real Time Date Request (Y= on line; N= offline)_

&nbsp;&nbsp;&nbsp;&nbsp;ResponseStatus     = _Responsiveness Status_

&nbsp;&nbsp;&nbsp;&nbsp;StatusA            = _Status After Real Time Date Request  (Y= on line; N= offline)_

&nbsp;&nbsp;&nbsp;&nbsp;ManagingSystem     = _TEMS agent is connected with_


<u>When StatusA= "N" and ResponseStatus= "NO response" this could have the following reasons:<u>

1. In big environments with thousand of agents it is normal that agents are stopped (for example because of a maintenance window). In this specific case it could be that just after the real time data request the agent was stopped manually, hence no data was send back to the TEMS. The tool assumes that agent is not responsive and no further checks are performed (to reduce the run time). Therefore you need to use at least two "Consecutive True Intervals" setting in the situation definition. Then you will only get alerts when agent did not respond two times in a row. 

1. Sometimes an ITM Server (TEMS) is restarted due maintenance activities. Agents are going offline or switching to the failover TEMS. From the check responsiveness procedure's point of view following could happen: Skript is started and creates a status list of agents connected> then it requests data for those agents on RTEMS1 > now RTEMS1 is stopped, agents are going OFF-LINE and will not provide the data requested> script creates another agent status list and finds those agents marked OFF-LINE (which were online just now) > agents are outlined with StatusA= "N" and ResponseStatus= "NO response". In this circumstance you may see a lot of not-responsive agents, that's an additional reason to use more then one "Consecutive True Intervals" in your situation definitions. Similar behavior could be seen while agent are switching back from the failover to the primary RTEMS.

1. Also, it may happen that an agent does not answer's in time (default timeout is 60 seconds) but does answer quickly in next interval. This could be related to temporary higher load on a ITM Servers or due network issues. This is another reason why you should use at least two "Consecutive True Intervals" in your situation definitions.

1. Agent times out and goes off line after data was requested. Here no further actions are required. The MS-OFFLINE situation will trigger this event and your defined "Agent Offline Process" takes place. You may create a "Warning" ITM situation to be notified in such a case and eventually perform some analysis.

**Conclusion:**

You may consider agents as not-responsive only when **StatusA**= "Y" and **ResponseStatus**= "NO response". In case of StatusA="N" agent was most likely restarted or stopped manually due maintenance actions. However, at the end of the day further selective analysis could be performed for both situations (to find any pattern/message which could point to a root cause why agents stops being responsive).

<u> **SAMPLE Situations**<u> 
1. Situation to be alerted for not-responsive agents (critical)

    ![sitcrit](https://user-images.githubusercontent.com/22491423/52493039-d77a1080-2bca-11e9-827a-e4d15fbc99f7.png)
1. Situation to be alerted when agent "eventually" went offline after realtime data request (warning)

    ![sitwarn](https://user-images.githubusercontent.com/22491423/52493366-90404f80-2bcb-11e9-8618-c4dbf73e89e2.png)

### 3.2 Attributes

Two groups exists:

1. Responsiveness attributes: Data gathered using script **check_resp.pl**. This attribute group is displayed as K55 RESPONSIVENESS in the situation editor.
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Node** : The managed system name of the agent. The type is string (32 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Timestamp** : The value is the time collected from the agent system when the data row was built and sent from the agent to the Tivoli Enterprise Monitoring Server (or stored for historical purposes). It represents the local time zone of the agent system. The type is timestamp.
<br>&nbsp;&nbsp;&nbsp;&nbsp;**ManagedSystemName** : Agent Manged System Name. The type is string (64 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**ProductCode** : ITM product code ( e.g. UX; NT,...). The type is string (2 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**StatusB** : Agent status before script execution ( "Y" ON-LINE, "N" OFF-LINE). The type is string (1 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**ResponseStatus**: Status if agent is responsive or not (provides data). The type is string (16 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**StatusA**: Agent status after script execution ( "Y" ON-LINE, "N" OFF-LINE). The type is string (1 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**ManagingSystem** : TEMS Agent is connected to. The type is string (64 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Hostname** : Host the non-responsive agent is running on. The type is string (34 bytes long).


2. Summary attributes: Data gathered from log files **${K55_LOGDIR}/checkresp_${K55_TEMS_NAME}_summary.log** (created by script check_resp.pl during runtime). This attribute group is displayed as K55 SUMMARY in the situation editor.
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Node** : The managed system name of the agent. The type is string (32 bytes long).
Timestamp
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Timestamp** : The value is the time collected from the agent system when the data row was built and sent from the agent to the Tivoli Enterprise Monitoring Server (or stored for historical purposes). It represents the local time zone of the agent system. The type is timestamp.
<br>&nbsp;&nbsp;&nbsp;&nbsp;**TemsNode** : TEMS Name the not-responsive agent is connected with. The type is string (32 bytes long).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**NotResponsive** : Amount of not responsive agents (for the configured agent type). The type is integer (32-bit counter).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Offline** : Amount of offline agents (for the configured agent type). The type is integer (32-bit counter).
<br>&nbsp;&nbsp;&nbsp;&nbsp;**Responsive** : Amount of agents responded in time (for the configured agent type). The type is integer (32-bit counter).

### 3.3 Workspaces

There are workspaces defined by default. But you can easily create your own by using Tivoli Enterprise Portal.

Sample:
![imageworks](https://user-images.githubusercontent.com/22491423/53029182-99051100-3468-11e9-80b6-41a13d5b6d14.png)

## 4 RUNTIME

Depending on the parameters used and the amount of existing agents it can take time until procedure is finished. The  "TEMS Node ID" configuration parameter is passed to the script ("-n" argument ). Thus it runs the procedure for each TEMS separately and in parallel. It should not impact ITM HUB TEMS server performance, at least it was not seen during the test with 8 RTEMS and approximately 1200 agents connected per TEMS. You may see a slightly higher CPU utilization for about 30 seconds on the HUB and for some seconds on the RTEMSs. The runtime depends on the amount of agents connected to a TEMS, bandwidth and amount of not responsive agents (because TEMS is waiting one minute for the agents to respond, see parameter _-o : SQL Timeout value, default is 60 = 1min_). 



## 5. TROUBLESHOOTING and files created

The files created are:

| File        | Description |
| ----------- | ----------- |
| LOGDIR/checkresp.[TEMS Node Id].messages-0.log | Procedure message flow |
| LOGDIR/checkresp.[TEMS Node Id].messages-1.log | Procedure message flow previous run|
| LOGDIR/checkresp.[TEMS Node Id].summary.log | Summary results |
| LOGDIR/checkresp.[TEMS Node Id].responsive.log | List of responsive agents| 
| LOGDIR/checkresp.[TEMS Node Id].notresponsive.log | List of not-responsive agents|  

Check logs or run the procedure with "-pr" argument (messages are written to STDOUT) and check message flow for any PERL or other errors reported.

<u>Linux/Unix:<u>

`/opt/IBM/ITM/lx8266/55/bin/check_resp.pl -s itm63s113 -p 1920 -u sysadmin -w mypass -n REMOTE1_LAB -t nt lz ux -pr -l /tmp`

<u>Windows:<u>

`C:\IBM\ITM\TMAITM6\check_resp.pl -s itm63s113 -p 1920 -u sysadmin -w mypass -n REMOTE1_LAB -t nt lz ux -pr -l C:\TEMP`

If you get the following error while executing the script on Linux/Unix:

`bash: /opt/IBM/ITM/lx8266/55/bin/check_resp.pl: /usr/bin/perl^M: bad interpreter: No such file or directory`

Please do the following:
<br>` sed -e "s/^M//" scriptname > newscriptname `

Or open script with _vi_ and do the following:
<br>`:e ++ff=unix` 
<br>`:set list `
<br>`:%s/^M//g`
<br>`# To enter ^M, type CTRL-V, then CTRL-M. That is, hold down the CTRL key then press V and M in succession.`

Alternatively you can execute the script as shown below, that way you will not get the shell related error:
<br>`/usr/bin/perl /opt/IBM/ITM/lx8266/55/bin/check_resp.pl ...`

