I will be keeping this page here, but all to-do items have been moved to the issues section of the repository. Any new changes should be proposed there instead of on this page.

# Linux
- [ ] automate adding users and changing passwords?
- [x] correct the sed command for "Permit root login"
- [x] append the following to /etc/pam.d/common-auth
    ```bash
    auth required pam_tally2.so deny=5 onerr=fail unlock_time=1800
    ```
- [ ] add check for sudoers
- [x] edit /etc/lightdm/users.conf
    ```bash
    allow-guest=false
    ```
- [x] create a ~~menu system~~ config file rather than just autorun
- [ ] setup auditing
  - [x] Install auditd
  - [ ] configure /etc/audit/auditd.conf
- [ ] group management
- [ ] setup unattended-upgrades
  - [x] Install unattended-upgrades
  - [x] Enable Unattended-upgrades
  - [ ] Configure unattended-upgrades
  - [ ] Automatically run unattended-upgrades
- [ ] ```ss -ln```
- [ ] Search for 'john the ripper'
- [x] Replace ```apt-get upgrade -y``` with ```apt-get dist-upgrade -y```
# Windows
- [x] start working on Powershell script
