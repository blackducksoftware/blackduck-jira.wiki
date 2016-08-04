# Design Overview

The following pertains to v1.0.1-SNAPSHOT:

* HubJiraTask is a task, periodically invoked by JIRA, scheduled by HubMonitor.
  * Figures out the notification date range to request
  * Uses ticketGenerator to generate JIRA issues (tickets)
* TicketGenerator: 
  * Uses the NotificationService to fetch notifications from the Hub.
  * Uses JiraNotificationProcessor to generate Events from those notifications. An event contains a set of instructions for JiraIssueHandler (everything it needs to know about the issue to generate).
  * Uses JiraIssueHandler to generate a JIRA issue for each event.
* JiraNotificationProcessor uses ConverterLookupTable to get, for each incoming notification, the appropriate Converter.
* ConverterLookupTable has a Map that maps notification types (NotificationItem subclasses) to converters.
* A Converter converts a notification into one or more Events. Each Converter is notification-type-specific.
* JiraIssueHandler knows how to create/update issues in JIRA. An Event tells it what to do.

![Design Diagram](https://github.com/blackducksoftware/hub-jira/blob/vulnerabilities/src/main/resources/Design_v01.png)

