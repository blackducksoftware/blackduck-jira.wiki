### Pre-requisites
- Must have the Hub configuration plugin (hub-atlassian-config) plugin installed and configured on your Jira server. https://github.com/blackducksoftware/hub-atlassian-config
- Atlassian JIRA [6.4 - 7.0]

## Configuration

1. Log into Jira as a System Admin
2. Go to the "Add-ons" section
3. Go to Hub Admin
4. Configure Server connection configuration
5. Go to Hub Jira (still in the "Add-ons" section)
6. In the section "Interval"
    - In the field "Interval between updates (in minutes)", please enter the amount of time to wait before the plugin should wake up and check for Hub notifications and perform the necessary actions.
7. In the section "Project Mapping"
    - Enter the Jira Project in the left text field, and enter the Hub Project in the right text field
    - IMPORTANT : the Jira Project must have the issue type of Task
    - To add more mappings, Click the "Add Project Mapping" button
8. In the section "Ticket Criteria"
    - In the section "Create tickets for the selected policy violations"
        - Select the Policy violations that you want tickets for created for
9. Click Save in order to save the configuration
    - IMPORTANT :  The User that saves the configuration is used to create/manage the tickets


## Ticket handling

- The first time the scheduled job runs it will create:
    1. 2 Issue Types - Hub Policy Violation and Hub Security Vulnerability
    2. 2 Screens - Hub Policy Screen and Hub Security Screen
    3. 5 Custom fields - Hub Project, Hub Project Version, Hub Component, Hub Component Version, and Hub Policy Rule.
        * Hub Project, Hub Project Version, Hub Component, Hub Component Version are mapped to both the screens (Hub Policy Screen and Hub Security Screen)
        * Hub Policy Rule is only mapped to Hub Policy Screen
    4. 1 Field Configuration - The Hub Field Configuration includes all of the default fields including our custom fields and makes all fields Optional except for summary and issuetype
    5. 1 workflow - we import our Hub Workflow, see the following image

Hub Workflow : 
![](https://github.com/blackducksoftware/hub-jira/blob/master/Hub Workflow.png)

    6. The screens are mapped to our issue types
    7. Our Issue Types will be added to the Jira Projects that have been configured in the Project Mapping
    8. Our workflow will be assigned to our Issue Types in the Jira Projects that have been configured in the Project Mapping

- In all future runs the scheduled job will attempt to setup/validate all of the things we create in order to maintain the environment that we expect

## Usage

- Tickets will only be created if :
    - A Component in the Hub violates a Policy Rule
    - That Policy Rule is selected in the Hub Jira config
    - That Hub Project is mapped to a Jira Project
- Tickets will only be closed if :
    - A Component in the Hub with a violation has that violation overriden
    - That Policy Rule is selected in the Hub Jira config
    - That Hub Project is mapped to a Jira Project
- Tickets will only be re-opened if : 
    - A ticket is created for a Component in the Hub that violates a Policy Rule
    - That ticket gets closed
    - Then the Component in the Hub Project gets removed, and then re-added for some reason and triggers the same violation