### My Auditd events are syslogged, how do I sourcetype them correctly?

1. Make a 'local' directory in the TA app
2. Copy the TA's default props.conf to the local directory
3. Uncomment this block at the top of the local props.conf file:

    [syslog]

    TRANSFORMS-syslog_auditing = linux_audit

4. Install the TA on the heavy forwarders/indexers that cook your syslogged auditd events




