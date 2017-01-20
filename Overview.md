## Introduction

The Hub JIRA plugin is a JIRA add-on that enables organizations to use JIRA to manage and track issues related to their use of open source that are detected by Black Duck Hub.

Black Duck Hub (usually referred to in this documentation as "the Hub") is a risk management tool designed to help you manage the logistics of using open source software in your organization.

JIRA is issue tracking software that enables software development organizations to track and manage issues related to the software applications they are developing.

## Purpose

The Hub JIRA plugin is designed for organizations that use JIRA and want to manage open source-related issues the same way they track other software-related issues: In JIRA. It enables them to use the Hub to detect open source security risks and policy violations, and use JIRA to track those issues through the various steps required to investigate and eventually resolve each one.

The Hub JIRA plugin reads notifications from the Hub. The Hub generates notifications as important events occur. Here are a few examples of events that generate notifications:
* The introduction into a project BOM of a component with a known security vulnerability.
* The introduction into a project BOM of a component that violates a defined policy.
* The manual override of a policy violation on a component.

In response to the example events (notifications) listed above, the Hub JIRA plugin can:
* Create a JIRA issue to track security vulnerabilities on that component on that project.
* Create a JIRA issue to track that policy violation on that component on that project.
* Resolve the corresponding JIRA issue.

Once the plugin has created an issue in JIRA, users can take advantage of JIRA's capabilities to track and manage those issues. Issue-specific metadata is pulled from the Hub into each plugin-created JIRA ticket, providing access to that data through JIRA's search and reporting capabilities.