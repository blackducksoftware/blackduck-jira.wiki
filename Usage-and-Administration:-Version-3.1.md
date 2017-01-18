### Pre-requisites

- Atlassian JIRA [7.1.0 - 7.2.x]
- Hub 3.4 or newer. See [Feature Support by Hub Version](https://github.com/blackducksoftware/hub-jira/wiki/Feature-Support-by-Hub-Version).
- Hub Admin plugin (hub-atlassian-config) plugin, installed and configured on your JIRA server. You can download the Hub Admin plugin [here](https://github.com/blackducksoftware/hub-atlassian-config/releases). The [Installation](https://github.com/blackducksoftware/hub-jira/wiki/Installation) page outlines the steps for installing a JIRA plugin.

## Initial Setup (by a System Administrator)

### Granting users access to the plugin configuration screen

1. Log into JIRA as a System Admin.
1. If you plan to allow non-System Admin users to configure the hub-jira plugin: Determine which JIRA user group(s) will be able to configure the hub-jira plugin, and make sure all users that should be able to configure the hub-jira plugin are assigned to those groups. These groups are referred to as "configuration-enabled groups", and users in these groups will are to as "configuration-enabled users".
1. Go to the "Add-ons" section
1. Go to Hub Admin
1. Configure the Hub Server connection details
1. Go to Hub JIRA (still in the "Add-ons" section). The Admin tab will display first.
1. If you plan to allow non-System Admin users to configure the hub-jira plugin: On the Admin tab:
  1. In the "Groups that can access the Hub JIRA configuration" field: Add the configuration-enabled groups.
  1. Click Save.
1. If you do NOT plan to allow non-System Admin users to configure the hub-jira plugin, you will need to do all of the plugin configuration described below.

### Plugin Logging Configuration

Because recent error messages are displayed on the configuration screen, logging may not be needed.

If you want to see the logs from the Hub JIRA plugin, to see issues that get logged or to see what the plugin is doing, you can do either of the following options. (See the logs in the catalina.out file of the server)

* Temporary logging configuration, will only last to the next server restart
     1. Log into JIRA, as an Admin, go to the the Administration section
     2. Click the System tab
     3. Under the TROUBLESHOOTING AND SUPPORT section, click Logging and profiling
     4. Under Default Loggers, click the Configure link
     5. Enter com.blackducksoftware for the package name to get all the blackduck logs
     6. And enter the log level you would like to have, most log messages are logged at the DEBUG level so set it to INFO if you don't want it to be very verbose

* Permanent logging configuration, will persist through server restarts 
    1. You will need to edit 'WEB-INF/classes/log4j.properties' 
    2. Add the following lines to the log4j.properties file :
        log4j.logger.com.blackducksoftware = DEBUG, console, filelog
        log4j.additivity.com.blackducksoftware = false

## Configuration by a configuration-enabled user (or a JIRA System Admin)

Configuration-enabled users (set up by a System Administrator as described above) will be able to configure the plugin by accessing the following URL: (JIRA url)/plugins/servlet/hub-jira-integration

## Plugin Configuration: Basic

On the Hub JIRA configuration screen, Basic tab:

  1. In the section "Interval"
    - In the field "Interval between updates (in minutes)", enter the amount of time to wait before the plugin should wake up and check for Hub notifications and perform the necessary actions.
  1. In the section "Project Mapping"
    - Enter the JIRA Project in the left text field, and enter the Hub Project in the right text field
    - To add more mappings, Click the "Add Project Mapping" button
  1. In the section "Ticket Criteria"
    - In the section "Create tickets for the selected policy violations"
        - Select the Policy violations that you want tickets for created for. (Disabled policies are shown in strikethrough font.)
    - In the section "Create tickets for Vulnerabilities?"
        - Choose "do" or "do not", depending on whether or not you want the plugin to generate vulnerability issues in response to Hub notifications.
  1. Click Save (near the bottom of the screen) in order to save the configuration
    - Note:  The user account of the user that saves the configuration becomes the user account used by the plugin to create/manage the tickets 

## Plugin Configuration: Advanced

On the Hub JIRA configuration screen, Advanced tab:

The configuration performed via the Advanced tab is optional. You only need to use the Advanced tab if you want Hub field data (Project, Project Version, Component, Component Version, and/or Policy Rule) copied to other JIRA fields. If you do:

  1. In the section "Field Mapping": For each Hub field you want mapped to a JIRA field: 
    - In the Hub Field column: Select the name of the source field.
    - In the JIRA Field column: Select the name of the target field.
  1. If you need another row, click on the Add Field Copy Mapping button.
  1. Click Save (near the bottom of the screen) in order to save the configuration

## Viewing and Resetting Error Messages

Errors that occur during the run of the periodic task (Ex: connection to the Hub, internal failure, cannot created tickets, etc.) will appear at the bottom of the Hub JIRA configuration, regardless of which configuration tab is selected. The format of the date in each message is MM/DD/YYYY. You can use the trash can icon next to each message to clear that message. 

The Reset button that appears below the error messages should *only* be used if the same error keeps recurring every time the periodic task runs due to a notification that the plugin cannot handle. The reset button causes the plugin to skip over all notifications generated between the last successful run and the time the reset button is pressed, so it should only be used if the plugin is stuck on a notification it cannot handle.

## Automated Setup of JIRA Issue Types, Screens, Workflow, and Projects

- The first time the scheduled job runs it will create the following Hub-specific JIRA objects:
    1. 2 Issue Types - Hub Policy Violation and Hub Security Vulnerability
    2. 2 Screens - Hub Policy Screen and Hub Security Screen
    3. 5 Custom fields - Hub Project, Hub Project Version, Hub Component, Hub Component Version, and Hub Policy Rule.
        * Hub Project, Hub Project Version, Hub Component, Hub Component Version are mapped to both the screens (Hub Policy Screen and Hub Security Screen)
        * Hub Policy Rule is only mapped to Hub Policy Screen
    4. 1 Field Configuration - The Hub Field Configuration includes all of the default fields including the Hub-specific custom fields and makes all fields Optional except for summary and issuetype
    5. 1 workflow - The Hub Workflow is imported automatically. See the workflow image below.
    6. The screens are mapped to the Hub issue types
    7. The Hub Issue Types will be added to the JIRA Projects that have been configured in the Project Mapping
    8. The Hub workflow will be assigned to the Hub Issue Types in the JIRA Projects that have been configured in the Project Mapping

Hub Workflow : 
![](https://github.com/blackducksoftware/hub-jira/blob/master/Hub Workflow.png)


- In all future runs the scheduled job will attempt to setup/validate all of the Hub-specific JIRA objects in order to maintain the environment that the plugin expect

## Plugin Operation (Ticket Creation)

See [Feature Support by Hub Version](https://github.com/blackducksoftware/hub-jira/wiki/Feature-Support-by-Hub-Version) for details on which plugin features are supported by Hub version.

The description below describes the default ticket handling, which includes automatic resolving and re-opening of JIRA issues based on Hub events. The instructions for disabling the resolving and re-opening of JIRA issues by the plugin are included in the Disabling Automatic Resolving and Re-Opening of Issues below.

- Tickets will only be created if :
    1. For Policy Violations : 
        - A Component in the Hub violates a Policy Rule (creates a Hub Policy Violation issue)
        - That Policy Rule is selected in the Hub JIRA config
        - That Hub Project is mapped to a JIRA Project
    2. For Vulnerabilities :
        - Creation of tickets for Vulnerabilities is enabled on the plugin configuration screen
        - A Component in the Hub is added to the BOM which has vulnerabilities, or, due to a change to the Knowlege Base, vulnerabilities are added/changed/removed, and the result is that the component has at least one vulnerability.
        - That Hub Project is mapped to a JIRA Project
- Policy Violation Tickets will only be Resolved if:
    - A Component in the Hub with a violation has that violation overridden OR that Component is removed from the BOM
    - That Policy Rule is selected in the Hub JIRA config
    - That Hub Project is mapped to a JIRA Project
    - The Policy Violation Issue Type is configured to use the BDS Hub Plugin Workflow
- Policy Violation Tickets will only be re-opened if: 
    - They have the Resolved status (Policy Violation Tickets will not be re-opened by the plugin if the status is Closed)
    - The Component in the Hub with a violation has the violation override removed OR that Component is re-added to the BOM
    - The Policy Violation Issue Type is configured to use the BDS Hub Plugin Workflow (this is the default configuration)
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

To disable the automatic resolving and re-opening of issues for a JIRA project:

1. In the Hub JIRA configuration screen, the JIRA project must be mapped to a Hub Project, and that configuration must have been saved. Perform this step if it has not already been done.
1. Disable the periodic task by going to Admin > Add-ons > Manage add-ons, expand the Hub JIRA Plugin panel, and click Disable.
1. Go to the JIRA Project setup by going to Admin > Projects, and click on the project name. 
1. In the Workflows section, click on the Workflow Scheme. You'll see that the Hub Policy Violation and Hub Security Vulnerability issue types are assigned to the BDS Hub PlugIn Workflow. 
1. Move the Hub Policy Violation and Hub Security Vulnerability issue types to another workflow listed on that screen (the "target workflow") by clicking on the (Assign) link in the target workflow row,  selecting the Hub Policy Violation and Hub Security Vulnerability issue types, and clicking Finish.
1. Click Publish.
1. On the Publish Workflows screen, map BDS Hub PlugIn Workflow states to target workflow states for each issue type.
1. Click Associate.
1. Enable the plugin.

## Periodic Task Timeout

Creation and update of JIRA issues is performed by a periodic task that is scheduled to run at an interval specified in the Hub JIRA Plugin configuration ("Interval between updates (in minutes)"). The periodic task will be cancelled if it does not complete in an time period equal to the interval times 4. If the task does time out, it will try again at the next interval to process the notifications it did not complete when it was cancelled. If the task is timing out frequently, you may be able to reduce the number of task timeouts by increasing the "Interval between updates (in minutes)" value on the Hub JIRA configuration screen. For example, increasing the interval from 1 to 2 increases the task timeout period from 4 minutes to 8 minutes.