![LDAP Groups Sync for JIRA](https://raw.githubusercontent.com/Autodesk/jira-ldap-group-sync-plugin/master/src/main/resources/images/passing.svg)

Welcome! Here is [**Quick Start Document**](https://github.com/Autodesk/jira-ldap-group-sync-plugin/wiki/Quick-Start-Document) to start using this plugin.

Synchronize automatically or On-demand basis, your Active Directory or LDAP security groups and email distribution lists with JIRA groups

This plugin provides:
- Service Schedule within JIRA to sync mapped email distribution list and LDAP security groups
- Run Sync Console to sync for On-demand basis
- REST API to trigger to Sync from CLI and for Self Service
- Supports one level depth nested email distribution list and security groups

Notes:
- Does not support to Sync JIRA default groups
- Max query member range 0-1000