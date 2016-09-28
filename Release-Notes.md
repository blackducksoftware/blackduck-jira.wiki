Release Notes

2.0.0

1. Support for 6.4.0 to 7.0.11
1. Creating our own Issue Types / Custom Fields / Screen / Configurations/ Workflows
1. Handling Vulnerability Notifications
1. 1. All vulnerabilities generated for your mapped project will generate tickets
1. Handling deletions
1. 1. Any removal of policy violations, overrides or vulnerabilities will resolve tickets (3.3.1 required)
1. Hub Jira Configuration now shows errors that occurred during job run (Hub connection, ticket creation, permission errors, etc)

1.0.0

* Hub Jira configuration located in the Add-Ons section.
* Configurable Interval between notification checks/ticket creation.
* Configurable Mapping from Jira projects to Hub projects. Supports a many to many mapping.
* Configurable policy violations to create tickets for.
* Creates tickets when a Component in a Project/Version violates a defined Policy Rule.
* Closes tickets for Components that violate a Policy Rule, when that violation is overridden.
* Re-opens tickets when a new notification is sent out for the same Hub Project/Version, Component, and violation.