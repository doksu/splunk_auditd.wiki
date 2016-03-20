#Configuring auditd

The way auditd is configured can have a significant impact on the quality of the information logged. Below are a range of recommendations.

##Add auditing rules:

Below is an example of an auditing rule which logs all writes to files in /etc:

    echo "-w /etc -p wa -k etc_changes" >> /etc/audit/rules.d/audit.rules
    service auditd restart

For more information, please see the auditctl man page or https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security_Guide/sec-Defining_Audit_Rules_and_Controls_in_the_audit.rules_file.html

##Enable TTY logging
TTY logging logs all keystrokes that users make (except passwords, unless explicitly configured to do so).

    echo "session     required      pam_tty_audit.so enable=*" >> /etc/pam.d/password-auth-ac

For more information, please see: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security_Guide/sec-Configuring_PAM_for_Auditing.html

#SELinux
Even if you only enable SELinux in permissive mode (i.e. only logs denials, does not actually block anything) the Linux Auditd app for Splunk will be able to detect compromise no matter how noisy and badly configured SELinux may be. As a starting point, watch this video: https://www.youtube.com/watch?v=cNoVgDqqJmM (slides can be found here: http://people.redhat.com/tcameron/summit2010/selinux/SELinuxMereMortals.pdf)

The vendor's official documenation is also a good resource: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security-Enhanced_Linux/index.html