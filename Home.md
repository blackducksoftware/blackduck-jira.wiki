## Documentation

### Pre-requisites
- Must have the hub-atlassian-config plugin installed and configured on your Jira server. https://github.com/blackducksoftware/hub-atlassian-config
- 1.0.0 - Requires Atlassian Plugin SDK version 5.0.13

 You must install the SDK before you can build this version of the plugin. To build the plugin, you must do the following:

1. atlas-mvn clean - This removes the target folder and its contents (if it exists), providing you with a clean workspace in which to build. 

2. atlas-mvn package - This creates the local target folder, compiles the source, and create the plugin jar file.  Then, you install this plugin jar file (file name hub-jira-1.0.0.jar) into the Add-Ons section of your Jira server.
    
3. You can use the atlas-run command to run the plugin locally on your machine.

Refer to the Atlassian SDK documentation for further information on installing and using the Atlassian SDK, located at:

https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project

## Installation

1. Log into Jira as a System Admin
2. Go to the "Add-ons" section
3. Go to "Manage add-ons"
4. Click "Upload add-on" and select the hub-jira jar file
5. Click Upload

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
    - IMPORTANT : the User that saves the configuration is used to create/manage the tickets


## Ticket handling

- The Jira Projects configured in the mappings, must have the Issue Type of Task in order to create tickets
- To close tickets based on violation overrides, the Jira Project must have :
    - The Issue status of Done
    - A workflow that has a clear transition from the initial status to Done
- To re-open tickets that have been closed, the workflow of the Project must have a transition from Done to the initial status. And the transition must be called Reopen.

Working Example Workflow : 
![](https://github.com/blackducksoftware/hub-jira/blob/master/WorkflowExample.png)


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

## Release Notes

### 1.0.0
* Hub Jira configuration located in the Add-Ons section.
* Configurable Interval between notification checks/ticket creation.
* Configurable Mapping from Jira projects to Hub projects. Supports a many to many mapping.
* Configurable policy violations to create tickets for.
* Creates tickets when a Component in a Project/Version violates a defined Policy Rule.
* Closes tickets for Components that violate a Policy Rule, when that violation is overridden.
* Re-opens tickets when a new notification is sent out for the same Hub Project/Version, Component, and violation.
