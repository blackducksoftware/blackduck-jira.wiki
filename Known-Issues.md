### Version 3.1.0 and later
- If the user is not already logged into the Hub in the same browser, the link to the project version that appears in issue descriptions will not work correctly.

### Version 3.0.1 and later
- If the user is not already logged into the Hub in the same browser, the link to vulnerable components that appears in Vulnerability issue descriptions will not work correctly.

### Version 3.0.1
- Under certain circumstances (depending on the custom fields that exist on the JIRA system) the periodic task can throw a null pointer exception in HubFieldScreenSchemeSetup.addHubTabToScreen(), preventing policy violation issues from being created.

### Version 1.0.0-3.0.0
- If any Hub policy rule description contains an embedded linefeed character, Hub Jira configuration save will fail. (Trailing newlines do not cause a problem.)

### Version 2.0.0, 2.0.1
In Jira 7.0 : 
- In the Hub-specific Issue Types, the Black Duck Hub web-panel will not appear, so the Hub-specific custom fields will show up just like any other custom fields in the Details section


### Version 2.0.1, 3.0.0
- If upgrading from a previous version of the Hub Jira plugin, the plugin will not recognize JIRA issues created by an earlier version of the plugin. As a result, it may create JIRA issues that duplicate those created by an earlier version of the plugin, and they will not close issues created by an earlier version of the plugin.
- If upgrading from a previous version of the Hub Jira plugin, you may need to clear your browser cache in order to render the Hub Jira configuration page correctly