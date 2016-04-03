### My Auditd events are syslogged, how do I sourcetype them correctly?

1. Make a 'local' directory in the TA app
2. Copy the TA's default props.conf to the local directory
3. Uncomment this block at the top of the local props.conf file:

    [syslog]

    TRANSFORMS-syslog_auditing = linux_audit

4. Install the TA on the heavy forwarders/indexers that cook your syslogged auditd events

### Why does the app use a custom datamodel?

The Linux Auditd app is designed to work from the smallest to the largest Splunk environments indexing 10s of GBs of Auditd events per day. The only practical way to facilitate the SOC dashboard and ES correlation search at scale is by using a custom datamodel so acceleration can be used.

### Why is the pivot command used instead of tstats?

The principal reason for choosing to use the pivot command instead of tstats for querying the datamodel is to allow for real-time searches. The Linux Auditd app does not ship with real-time searches, however one may wish to change the SOC dashboard's indicators to real-time searches and in that case pivot is required.