#About
_The Audit Experiment_ is a honeypot designed to produce interesting audit events for the development of the Linux Auditd app for Splunk (https://splunkbase.splunk.com/app/2642/). The data is ingested into Splunk, accessible to the world and has a guest account (username: 'guest' password: 'auditd') you can use to login and try the Linux Auditd app: ~~https://auditd.mooo.com:8000~~ **PLEASE NOTE: DUE TO LITIGATION BETWEEN THE ISP AND THEIR WHOLESALER, THE HONEYPOT IS CURRENTLY WITHOUT INTERNET** - please see http://www.fastel.com.au/ for more information.

#Why?
By their very nature, audit logs generally can't be shared or used for development activities. Without a project such as this we wouldn't have sufficient and varied enough data to develop this app to its full potential. We are simply collecting the noise of bad actor activity on the Internet.

#I'm doing academic research, can I use the data?
Be my guest. You can download the logs wholesale by exporting them via the Splunk web interface. I'm also happy to provide details of the configuration, such that you can replicate it for more rigorously controlled experiments.

#How is the honeypot configured?
It's a recycled single core i686 netbook with a gig of RAM running CentOS 6, but it does the job. SELinux TE, RBACs and MCS have been used to harden the machine and provide interesting audit events. Most of the filesystem is audited for reads/writes/attribute changes using auditctl - this too provides a wealth of interesting events. Splunk and the Linux auditd app have been installed, then confined with SELinux (https://github.com/doksu/selinux_policy_for_splunk). SSH is open to the world with the following [exceptions](https://github.com/doksu/splunk_auditd/wiki/The-Audit-Experiment#permanently-disqualified-parties). Root login via SSH has been disabled and the login banner provides guest credentials to give anyone the ability to login and have a poke around without the need to brute-force their way in. For the benefit of the community, Splunk is also accessible to the world and has a guest account (username: 'guest' password: 'auditd') you can use to login and try the Linux Auditd app: https://auditd.mooo.com:8000

#What happens if the honeypot is compromised?
Great, so long as we can collect the audit logs (they're the only thing of value on the machine), the experiment can be considered a success; we will learn from the breach, then rebuild the machine with the lessons learnt. However, the likelihood of complete compromise is very low given the mitigations in place. Even on its own, confining users with SELinux RBACs (the means by which Domain/Type Enforcement is applied to users) significantly mitigates the damage that can be caused.

#Permanently Disqualified Parties
Brute-force attempts in the context of this experiment are fine to the point of DOS, however the following subnets have demonstrated that they intend to continuously and mindlessly brute-force the root account even though the SSH banner says it's disabled, consuming vast amounts of electricity in the process and giving us no valuable data in return. Our interest here is in what users do once they've logged in and as these parties will never succeed they have been blocked:

    *222.0.0.0/8
    *221.0.0.0/8
    *43.255.190.0/24
    *182.96.0.0/16