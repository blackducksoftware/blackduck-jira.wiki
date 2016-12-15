### Version 1.0.0-3.0.0
    - If any Hub policy rule description contains an embedded linefeed character, Hub Jira configuration save will fail. (Trailing newlines do not cause a problem.)

### Version 2.0.0, 2.0.1
In Jira 7.0 : 
    - In the Hub-specific Issue Types, the Black Duck Hub web-panel will not appear, so the Hub-specific custom fields will show up just like any other custom fields in the Details section


### Version 2.0.1, 3.0.0
- If upgrading from a previous version of the Hub Jira plugin, the plugin will not recognize JIRA issues created by an earlier version of the plugin. As a result, it may create JIRA issues that duplicate those created by an earlier version of the plugin, and they will not close issues created by an earlier version of the plugin.
- If upgrading from a previous version of the Hub Jira plugin, you may need to clear your browser cache in order to render the Hub Jira configuration page correctly