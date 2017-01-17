To troubleshoot any issues with the Hub Jira plugin:

## Steps that can be performed by a configuration-enabled user

1. Go to the Hub Jira configuration (In JIRA: Admin > Add ons > Hub Jira). 
1. Scroll to the bottom of the page. 
1. If the section Ticket Creation Errors exists, use the error message timestamp to look for error messages that may be related to the problem you are experiencing. Use the "+" icon to see more details about each error message (if they are available). 

## Steps that require both a JIRA Administrator and a user

A JIRA Administrator needs to enable debug-level logging (if it has not already been enabled):

1. In JIRA, go to Admin > System.
1. Click on Logging and profiling.
1. If com.blackducksoftware.integration does not appear in the Package name list, click Configure logging level for another package to add it.
1. Set the logging level for com.blackducksoftware.integration to DEBUG.

A JIRA user should then perform the steps required in the Hub and/or JIRA to reproduce the problem (which should cause debug messages to be written to the log). For example, if the problem occurs during JIRA issue creation, the user should perform actions in the HUB that cause a new JIRA issue to be created.

A JIRA Administrator should then get the log file:

1. In JIRA, go to Admin > System.
1. Click on Atlassian support tools.
1. Click on the Support Zip tab.
1. Deselect all checkboxes except Tomcat Logs and Limit File Sizes.
1. Click Create.
1. In older JIRA versions, the file path to the support zip file (on the JIRA server) is show on the screen ("Your support zip file is ready and can be found at: ...). Retrieve the support zip from the JIRA server. 
1. In newer JIRA versions, you can download the support zip file via the browser.

The file tomcat-logs/catalina.out (within the support zip file) should contain log messages (from com.blackducksoftware.integration classes) that will help troubleshoot the issue.