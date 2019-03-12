[1. INSTALLATION](#1-installation)

[2. CONFIGURATION](#2-configuration)

[2.1 Initial Configuration](#21-initial-configuration)

[2.2 Advanced configuration](#22-advanced-configuration)

[3 CUSTOMIZATION ](#3-customization)

[3.1 Situations](#31-situations)

[3.2 Workspaces](#32-workspaces)

[4. RUNTIME](#4-runtime)

[5. TROUBLESHOOTING and files created](#5-troubleshooting-and-files-created)


## 1. INSTALLATION

1. If you did not done it already [download](http://adsf) the latest release of this tool on the host where you want to install the Agent Builder Custom agent
1. The zip downloaded contains the following files:
    * Readme
    * Agentbuilder Custom Agent install packages smai-agent_responsiveness-[version][zip,tgz]
    * Agentbuilder project AgentResponsiveness.zip

1. Unpack archive

* Windows: Use your favorite file archiver (for example 7zip) to unpack file smai-agent_responsiveness-[version].zip

* Unix/Linux: Use 'tar -xvf smai-agent_responsiveness-[version]tgz' (depending of your tar command version you uncompress it before using gunzip)

1. Navigate into the "K55 Agent Responsiveness\scripts\common" directory


## 2. CONFIGURATION

### 2.1 Initial Configuration

Agent can be configured either using cmd line (itmcmd config) or the GUI based configuration (itmcmd manage)

**Configure using CMD line:**

To configure the agent, run:

    >/opt/IBM/ITM/bin/itmcmd config -A 55
To start the agent, run:

    >/opt/IBM/ITM/bin/itmcmd agent start 55
To stop the agent, run:

    >/opt/IBM/ITM/bin/itmcmd agent stop 55

Sample configuration run:

    /opt/IBM/ITM/bin/itmcmd config -A 55
    Agent configuration started...
    Edit "Monitoring Agent for Agent Responsiveness" settings? [ 1=Yes, 2=No ] (default is: 1): 
    
    MyGlobalConfig : 
    Generell settings
    
    HUB TEMS hostname or IP address
    hubhost (default is: itm63s113): itm63s113
    HUB TEMS SOAP port (defaults are HTTP:1920 HTTPS:3661)
    soapport (default is: 1920): 
    Log directory where outputs should be saved (usually ITM logs folder)
    logdir (default is: /opt/IBM/ITM/logs): /opt/IBM/ITM/logs
    ITM user allowed to run SOAP queries
    user (default is: sysadmin): sysadmin
    ITM user password
    Enter password (default is: ***):  
    Re-type : password (default is: ***):  
    
    
    ResponsivenessNode : 
    A unique name, for example the TEMS ID set in the "TEMS Node ID" parameter

    'ResponsivenessNode' settings:  ResponsivenessNode=null 
    Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): 1
    ResponsivenessNode (default is: ): HUB_TEMSLAB
    Tivoli Managing Server node id (CMS_NODEID variable)
    TEMS Node ID (default is: ): HUB_TEMSLAB
    Agent type a responsive check should be performed for (e.g. lz nt ux)
    Agent Type (default is: ): lz nt
    
    'ResponsivenessNode' settings:  ResponsivenessNode=null 
    Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): 1
    ResponsivenessNode (default is: ): REMOTE1_LAB
    Tivoli Managing Server node id (CMS_NODEID variable)
    TEMS Node ID (default is: ): REMOTE1_LAB
    Agent type a responsive check should be performed for (e.g. lz nt ux)
    Agent Type (default is: ): lz nt
    
    'ResponsivenessNode' settings:  ResponsivenessNode=null 
    Edit 'ResponsivenessNode' settings, [1=Add, 2=Edit, 3=Del, 4=Next, 5=Exit] (default is: 5): 
    
    
    Will this agent connect to a TEMS? [1=YES, 2=NO] (Default is: 1): 
    
    Network Protocol [ip, sna, ip.pipe, ip.spipe, ip6, ip6.pipe or ip6.spipe] (Default is: ip.pipe): 
    
         Now choose the next protocol from one of these:                            
         - ip
         - sna
         - ip.spipe
         - ip6
         - ip6.pipe
         - ip6.spipe
         - 0 for none                                                               
    Network Protocol 2 (Default is: 0): 
    TEMS Host Name for IPv4 (Default is: sles1164): 
    IP.PIPE Port Number (Default is: 1918): 
    Enter name of KDC_PARTITION (Default is: null): 
    
    Configure connection for a secondary TEMS? [1=YES, 2=NO] (Default is: 2): 
    Enter Optional Primary Network Name or 0 for "none" (Default is: 0): 
    Disable HTTP? [1=YES, 2=NO] (Default is: 2): 
    Agent configuration completed...
    
**Configure using GUI:**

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

This "Agent Responsiveness" AB Agent is using Script Provider as main data collection source. And it is configured to run the Script every 5min. Therefore following is set by default for **this** Agent (time values "300" in seconds):

    CDP_DP_CACHE_TTL=300
    CDP_DP_SCRIPT_TIMEOUT=300
    CDP_DP_THREAD_POOL_SIZE=15
    CDP_DP_REFRESH_INTERVAL=300
    CDP_DP_IMPATIENT_COLLECTOR_TIMEOUT=10

You may change it if your require a different interval, for example change from 5min (300) to 15min (900) if you want  to run the script every 15min.


## 3 CUSTOMIZATION

### 3.1 Situations

<u> **Considerations**<u> 

The Tivoli Enterprise Portal view for the not-responsive agents (Navigator item "Responsiveness") is the following.

    ManagedSystemName       ProductCode StatusB ResponseStatus     StatusA  ManagingSystem
    --------------          ----------- ------- ----------------   -------  --------------
    itaipu000:LZ            ;LZ         ;Y      ;NO Response       ;Y       ;HUB_TEMSLAB
    krakow111:LZ            ;LZ         ;Y      ;NO Response       ;N       ;HUB_TEMSLAB

**Where:**

&nbsp;&nbsp;&nbsp;&nbsp;ManagedSystemName  = _Managed System Name_

&nbsp;&nbsp;&nbsp;&nbsp;ProductCode        = _Product Code_

&nbsp;&nbsp;&nbsp;&nbsp;StatusB            = _Status Before Real Time Date Request (Y= on line; N= offline)_

&nbsp;&nbsp;&nbsp;&nbsp;ResponseStatus     = _Responsiveness Status_

&nbsp;&nbsp;&nbsp;&nbsp;StatusA            = _Status After Real Time Date Request  (Y= on line; N= offline)_

&nbsp;&nbsp;&nbsp;&nbsp;ManagingSystem     = _TEMS agent is connected with_


<u>When StatusA= "N" and ResponseStatus= "NO response" this could have the following reasons:<u>

1. In big environments with thousand of agents it is normal that agents are stopped (for example because of a maintenance window). In this specific case it could be that just after the real time data request the agent was stopped manually, hence no data was send back to the TEMS. The tool assumes that agent is not responsive and no further checks are performed (to reduce the run time). Therefore you need to use the "Consecutive True Intervals" setting in the situation definition. Then you will only get alerts when agent did not respond two times in a row. 

1. Sometimes an ITM Server (TEMS) is restarted due maintenance activities. Agents are going offline or switching to the failover TEMS. From the check responsiveness procedure's point of view following could happen: Skript is started and creates a status list of agents connected> then it requests data for those agents on RTEMS1 > now RTEMS1 is stopped, agents are going OFF-LINE and will not provide the data requested> script creates another agent status list and finds now those agents marked OFF-LINE (which were online just now) > agents are outlined with StatusA= "N" and ResponseStatus= "NO response". In this circumstance you may see a lot of not-responsive agents, that's an additional reason to use more then one "Consecutive True Intervals" in your situation definitions.

1. Also, it may happen that an agent does not answer's in time (default timeout is 60 seconds) but does answer quickly in next interval. This could be related to temporary higher load on a ITM Servers or due network issue. This is another reason why you should use at least two "Consecutive True Intervals" in your situation definitions.

1. Agent times out and goes off line after data was requested. Here no further actions are required. The MS-OFFLINE situation will trigger this event and your defined "Agent Offline Process" takes place. You may create a "Warning" ITM situation to be notified in such a case and eventually perform some analysis.

**Conclusion:**

You may consider agents as not-responsive only when **StatusA**= "Y" and **ResponseStatus**= "NO response". In case of StatusA="N" agent was most likely restarted or stopped manually due maintenance actions. However, at the end of the day further selective analysis could be performed for both situations (to find any pattern/message which could point to a root cause why agents stops being responsive).

<u> **SAMPLE Situations**<u> 
1. Situation to be alerted for not-responsive agents (critical)

    ![sitcrit](https://user-images.githubusercontent.com/22491423/52493039-d77a1080-2bca-11e9-827a-e4d15fbc99f7.png)
1. Situation to be alerted when agent "eventually" went offline after realtime data request (warning)

    ![sitwarn](https://user-images.githubusercontent.com/22491423/52493366-90404f80-2bcb-11e9-8618-c4dbf73e89e2.png)

### 3.2 Workspaces

There are workspaces defined by default. But you can easily create your own by using Tivoli Enterprise Portal.

Sample:
![imageworks](https://user-images.githubusercontent.com/22491423/53029182-99051100-3468-11e9-80b6-41a13d5b6d14.png)

## 4 RUNTIME

Depending on the parameters used and the amount of existing agents it can take time until procedure is finished. The  "TEMS Node ID" configuration parameter is passed to the script ("-n" argument ). Thus it runs the procedure for each TEMS separately and in parallel. It should not impact ITM HUB TEMS server performance, at least it was not seen during the test with 8 RTEMS and approximately 1200 agents connected per TEMS. You may see a slightly higher CPU utilization for about 30 seconds on the HUB and for some seconds on the RTEMSs.



## 5. TROUBLESHOOTING and files created

The files created are:

| File        | Description |
| ----------- | ----------- |
| LOGDIR/checkresp.[TEMS Node Id].messages-0.log | Procedure message flow |
| LOGDIR/checkresp.[TEMS Node Id].messages-1.log | Procedure message flow previous run|
| LOGDIR/checkresp.[TEMS Node Id].summary.log | Summary results |
| LOGDIR/checkresp.[TEMS Node Id].responsive.log | List of responsive agents| 
| LOGDIR/checkresp.[TEMS Node Id].notresponsive.log | List of not-responsive agents|  

Check logs or run the procedure with "-pr" argument (messages are written to STDOUT) and check procedure flow and any PERL errors reported.
