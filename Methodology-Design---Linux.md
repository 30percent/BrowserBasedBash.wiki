This project is run based on LAMP (Linux, Apache, MySQL, PHP).  

### Linux:  
The server has to be setup with permissions specifically designed to handle semi-trusted users. The file-system is designed to handle similar to a home system while also being slightly more secure. The Operating System tested on is LUbuntu running in hypervisor VirtualBox, attached to network in NAT mode with the port forwarding of 80.
  
*Permissions*:

* All home directory folders are set to permission: 750 (rwx|r-x|---)
* All home directory files are set to permission: 740 (rwx|r--|---)
* All subdirectories of apache's web dir are: 755 (rwx|r-x|r-x)
* All php/html files are permission: 744 (rwx|r--|r--)
* Generated script files stored:
  * Permission: 740 (rwx|r--|---)
  * Group membership "daemon" owner "daemon"

*Users*:

* daemon: user executing AMP stack
* mrtodd: test user account. No special access, no password, member of daemon group

*File execution*:  
Rather than execute the scripts directly through PHP's shell_exec, the scripts are passed to a "exec.sh" in htdocs/script such that each script is executed by "mrtodd" rather than daemon. This allows us to adjust permissions for the executing user without breaking the PHP execution. To do this, we need the following in sudoers:

* daemon ALL=(mrtodd) NOPASSWD: /bin/bash /opt/lampp/htdocs/script/exec.sh *

This allows the server to execute as the test user without needing to enter password.