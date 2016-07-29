# Design Overview

The following pertains to v1.0.1-SNAPSHOT:

* HubJiraTask is a task, periodically invoked by JIRA, scheduled by HubMonitor.
* JiraNotificationProcessor uses ConverterLookupTable to get, for each incoming notification, the appropriate Converter.
* The Converter converts the notification into one or more Events.
* JiraIssueHandler knows how to create/update issues in JIRA. Each Event tells it what to do.

![Design Diagram](https://github.com/blackducksoftware/hub-jira/blob/vulnerabilities/src/main/resources/Design_v01.png)

