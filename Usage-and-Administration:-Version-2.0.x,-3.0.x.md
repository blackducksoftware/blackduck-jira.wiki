### Pre-requisites
- Must have the Hub Admin plugin (hub-atlassian-config) plugin installed and configured on your Jira server. You can download the Hub Admin plugin [here](https://github.com/blackducksoftware/hub-atlassian-config/releases). The [Installation](https://github.com/blackducksoftware/hub-jira/wiki/Installation) page outlines the steps for installing a JIRA plugin.
- Atlassian JIRA [6.4 - 7.0.11] for 2.0x
- Atlassian JIRA [7.1.0 - 7.2.x] for 3.0x
- Versions 1.0 through 3.0.1 require Hub 3.3.1 or newer (see [Feature Support by Hub version](https://github.com/blackducksoftware/hub-jira/wiki/Feature-Support-by-Hub-Version))
- Version 3.1 requires Hub 3.4 or newer.

## Logging

If you want to see the logs from the Hub Jira plugin, to see issues that get logged or to see what the plugin is doing, you can do either of the following options. (See the logs in the catalina.out file of the server)

* Temporary logging, will only last to the next server restart
     1. Log into Jira, as an Admin, go to the the Administration section
     2. Click the System tab
     3. Under the TROUBLESHOOTING AND SUPPORT section, click Logging and profiling
     4. Under Default Loggers, click the Configure link
     5. Enter com.blackducksoftware for the package name to get all the blackduck logs
     6. And enter the log level you would like to have, most of our logs go to the DEBUG level so set it to INFO if you dont want it to be very verbose

* Permanent logging, will persist through server restarts 
    1. You will need to edit 'WEB-INF/classes/log4j.properties' 
    2. Add the following lines to the log4j.properties file :
        log4j.logger.com.blackducksoftware = DEBUG, console, filelog
        log4j.additivity.com.blackducksoftware = false


## Initial Setup (System Administrator)

1. Log into Jira as a System Admin.
1. If you plan to allow non-System Admin users to configure the hub-jira plugin: 
  1. For version 2.0.0: Create a JIRA group named hub-jira, and add users to it. Any users added to this group will be able to configure the hub-jira plugin. These users are referred to as "configuration-enabled users"
  1. For later versions: Determine which Jira user group(s) will be able to configure the hub-jira plugin, and make sure all users that should be able to configure the hub-jira plugin are assigned to those groups. These groups are referred to as "configuration-enabled groups", and users in these groups will are to as "configuration-enabled users".
1. Go to the "Add-ons" section
1. Go to Hub Admin
1. Configure Server connection configuration
1. Go to Hub Jira (still in the "Add-ons" section)
1. If you plan to allow non-System Admin users to configure the hub-jira plugin and you are using version 2.0.1 or later: In the Admin section:
  1. In the "Groups that can access the Hub Jira configuration" field: Add the configuration-enabled groups.
  1. Click Save.
1. If you do NOT plan to allow non-System Admin users to configure the hub-jira plugin, also configure the plugin as described below.

## Configuration by a configuration-enabled user

Configuration-enabled users (set up by a System Administrator as described above) will be able to configure the plugin by accessing the following URL: (JIRA url)/plugins/servlet/hub-jira-integration

## Plugin Configuration

On the Hub Jira configuration screen:

  1. In the section "Interval"
    - In the field "Interval between updates (in minutes)", please enter the amount of time to wait before the plugin should wake up and check for Hub notifications and perform the necessary actions.
  1. In the section "Project Mapping"
    - Enter the Jira Project in the left text field, and enter the Hub Project in the right text field
    - To add more mappings, Click the "Add Project Mapping" button
  1. In the section "Ticket Criteria"
    - In the section "Create tickets for the selected policy violations"
        - Select the Policy violations that you want tickets for created for. (Disabled policies are shown in strikethrough font.)
  1. Click Save (near the bottom of the screen) in order to save the configuration
    - Note:  The user account of the user that saves the configuration is used to create/manage the tickets 

IMPORTANT: Errors that occur during the run of the periodic task (Ex: connection to the Hub, internal failure, cannot created tickets, etc.) will appear at the bottom of the Hub Jira configuration. The format of the date in each message is DD/MM/YYYY (v. 3.0.0) and MM/DD/YYYY (v. 3.0.1+). You can use the trash can icon next to each message to clear that message. In 2.0.1 and later, the Reset button that appears below the error messages should *only* be used if the same error keeps recurring every time the periodic task runs due to a notification that the plugin cannot handle. The reset button causes the plugin to skip over all notifications generated between the last successful run and the time the reset button is pressed, so it should only be used when the plugin is stuck on a notification it cannot handle.


## Automated Configuration of Issue Types, Screens, Workflow, and Projects

- The first time the scheduled job runs it will create the following Hub-specific JIRA objects:
    1. 2 Issue Types - Hub Policy Violation and Hub Security Vulnerability
    2. 2 Screens - Hub Policy Screen and Hub Security Screen
    3. 5 Custom fields - Hub Project, Hub Project Version, Hub Component, Hub Component Version, and Hub Policy Rule.
        * Hub Project, Hub Project Version, Hub Component, Hub Component Version are mapped to both the screens (Hub Policy Screen and Hub Security Screen)
        * Hub Policy Rule is only mapped to Hub Policy Screen
    4. 1 Field Configuration - The Hub Field Configuration includes all of the default fields including the Hub-specific custom fields and makes all fields Optional except for summary and issuetype
    5. 1 workflow - The Hub Workflow is imported automatically. See the workflow image below.
    6. The screens are mapped to the Hub issue types
    7. The Hub Issue Types will be added to the Jira Projects that have been configured in the Project Mapping
    8. The Hub workflow will be assigned to the Hub Issue Types in the Jira Projects that have been configured in the Project Mapping

Hub Workflow : 
![](https://github.com/blackducksoftware/hub-jira/blob/master/Hub Workflow.png)


- In all future runs the scheduled job will attempt to setup/validate all of the Hub-specific JIRA objects in order to maintain the environment that the plugin expect

## Ticket handling

See [Feature Support by Hub Version](https://github.com/blackducksoftware/hub-jira/wiki/Feature-Support-by-Hub-Version) for details on which plugin features are supported by Hub version.

The description below describes the default ticket handling, which includes automatic resolving and re-opening of JIRA issues based on Hub events. The instructions for disabling the resolving and re-opening of JIRA issues by the plugin are included in the Disabling Automatic Resolving and Re-Opening of Issues below.

- Tickets will only be created if :
    1. For Policy Violations : 
        - A Component in the Hub violates a Policy Rule (creates a Hub Policy Violation issue)
        - That Policy Rule is selected in the Hub Jira config
        - That Hub Project is mapped to a Jira Project
    2. For Vulnerabilities :
        - A Component in the Hub is added to the BOM which has vulnerabilities
        - That Hub Project is mapped to a Jira Project
- Policy Violation Tickets will only be Resolved if :
    - A Component in the Hub with a violation has that violation overriden OR that Component is removed from the BOM
    - That Policy Rule is selected in the Hub Jira config
    - That Hub Project is mapped to a Jira Project
- Policy Violation Tickets will only be re-opened if : 
    - They have the Resolved status (Policy Violation Tickets will not be re-opened by the plugin if the status is Closed)
    - The Component in the Hub with a violation has the violation override removed OR that Component is re-added to the BOM
- Vulnerability Tickets will only be resolved if:
    - Creation of tickets for Vulnerabilities is enabled on the plugin configuration screen
    - The corresponding Component in the Hub Project is removed from the BOM, or due to a change in the Knowledge Base, there are no more vulnerabilities on that component.
    - That Hub Project is mapped to a JIRA Project
    - The Vulnerability Issue Type is configured to use the BDS Hub Plugin Workflow (this is the default configuration)
- Vulnerability Tickets will only be re-opened if:
    - Creation of tickets for Vulnerabilities is enabled on the plugin configuration screen
    - The corresponding Component in the Hub Project is added to the BOM, or due to a change in the Knowledge Base, there are new, updated, or deleted vulnerabilities on that component, resulting in at least one vulnerability on that component.
    - That Hub Project is mapped to a JIRA Project
    - The Vulnerability Issue Type is configured to use the BDS Hub Plugin Workflow (this is the default configuration)

## Replacing the Workflow / Disabling Automatic Resolving and Re-Opening of Issues

This feature is available as of Hub Jira Plugin 3.0.1.

To disable the automatic resolving and re-opening of issues for a JIRA project:

1. In the Hub Jira configuration screen, the JIRA project must be mapped to a Hub Project, and that configuration must have been saved. Perform this step if it has not already been done.
1. Disable the periodic task by going to Admin > Add-ons > Manage add-ons, expand the Hub Jira Plugin panel, and click Disable.
1. Go to the JIRA Project setup by going to Admin > Projects, and click on the project name. 
1. In the Workflows section, click on the Workflow Scheme. You'll see that the Hub Policy Violation and Hub Security Vulnerability issue types are assigned to the BDS Hub PlugIn Workflow. 
1. Move the Hub Policy Violation and Hub Security Vulnerability issue types to another workflow listed on that screen (the "target workflow") by clicking on the (Assign) link in the target workflow row,  selecting the Hub Policy Violation and Hub Security Vulnerability issue types, and clicking Finish.
1. Click Publish.
1. On the Publish Workflows screen, map BDS Hub PlugIn Workflow states to target workflow states for each issue type.
1. Click Associate.
1. Enable the plugin.

## Periodic Task Timeout

This feature is available as of Hub Jira Plugin 3.0.1.

Creation and update of JIRA issues is performed by a periodic task that is scheduled to run at an interval specified in the Hub Jira Plugin configuration ("Interval between updates (in minutes)"). The periodic task will be cancelled if it does not complete in an time period equal to the interval times 4. If the task does time out, it will try again at the next interval to process the notifications it did not complete when it was cancelled. If the task is timing out frequently, you may be able to reduce the number of task timeouts by increasing the "Interval between updates (in minutes)" value on the Hub Jira configuration screen. For example, increasing the interval from 1 to 2 increases the task timeout period from 4 minutes to 8 minutes.