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


## Configuration

TODO

## Ticket handling

TODO

## Release Notes

### 1.0.0
* Hub Jira configuration located in the Add-Ons section.
* Configurable Interval between notification checks/ticket creation.
* Configurable Mapping from Jira projects to Hub projects. Supports a many to many mapping.
* Configurable policy violations to create tickets for.
* Creates tickets when a Component in a Project/Version violates a defined Policy Rule.
* Closes tickets for Components that violate a Policy Rule, when that violation is overridden.
* Re-opens tickets when a new notification is sent out for the same Hub Project/Version, Component, and violation.
