# Introduction

This documentation serves as a configuration guide for ARCSIM's OpenStack portal. Use this guide to set up your account to your specifications.

Last Updated
2024-10-21

> [!NOTE]
>Images supplied by ARCSIM come pre-configured with fail2ban and the UFW firewall enabled.  Our default fail2ban and UFW default configurations are shown in the tables in their respective sections.  It will be necessary to open ports using both UFW and the OpenStack security groups and rules.  See the notes below about configuration for more details.

# Fail2ban Configuration

The default configuration applies only to SSH connections and exempts subnets controlled by the University to help avoid accidentally getting locked out of a VM.  The default ban time is ten minutes after five attempts.  The configuration is handled by /etc/fail2ban/jail.local and all configuration changes should be made to this file so they don’t get overwritten during updates.

| Subnet          | Notes                                               |
| --------------- |:-------------------                                 |
| 130.111.0.0/16  | Static physical IP address on campus                |
| 140.111.0.0/16  | Dynamic IP address from tempest wireless on campus  |
| 10.96.0.0/16    | Administration VPN                                  |
| 10.98.0.0/16    | Remote Access VPN                                   |


To add additional IP addresses to the ignore list, edit the line starting with ignoreip and append your desired IP address or subnet.  The default ignoreip line is shown below for reference.

`ignoreip = 130.111.0.0/16 141.114.0.0/16 10.96.0.0/16 10.98.0.0/16`

To stop fail2ban, run

`sudo systemctl stop fail2ban`

To disable fail2ban from automatically starting at boot, run

`sudo systemctl disable fail2ban`

# UFW Configuration

| Port            | Description         |
| --------------- |:------------------- |
| 22              | SSH                 |           
| 80              | HTTP                |
| 443             | HTTPS               |
| 3389            | RDP                 |

The default configuration only opens ports 22, 80, 443, and 3389 for SSH, HTTP, HTTPS, and RDP respectively.  To add additional rules, use the following syntax by specifying either a service name for common services or the port number.  Below is an example of allowing web traffic on port 80 using both methods.

`sudo ufw allow http`

OR

`sudo ufw allow 80`

To disable ufw, run

`sudo ufw disable`

To re-enable ufw, run

`sudo ufw enable`

More common configuration examples can be found at the link below and the ufw man page shows the full range of available command line options.

Common UFW Configuration Examples: [https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands)

# Accessing OpenStack

The Rocky OpenStack cloud can be accessed at [cloud.acg.maine.edu](http://cloud.acg.maine.edu/).  You should have received an email with your specific account information.  It is strongly recommended that you change your password the first time you access the cloud.

# Changing Your Password

This can be done after logging in by clicking on your user name in the top right hand corner of the screen and selecting Settings.  This will take you to the settings screen.  On the left hand side of the screen you will see a link to Change Password.

![openstack1](https://github.com/user-attachments/assets/093373be-9f3d-4438-9f9e-9cddf05f2e92)

![openstack2](https://github.com/user-attachments/assets/435df5fd-f969-4f0f-b529-f97483800c15)

# Access and Security

## SSH Keys

Many images use cloud-init to set an ssh key for a specific user when a new instance is launched.  For many cloud images password login via SSH is disabled by default, which means that supplying a working key is required to login the first time.  If you are using your own images, as opposed to the stock images that ARCSIM supplies, you’ll likely need to have an SSH key setup in order to login to your VM.  OpenStack allows you to upload a previously created SSH key or can generate new ones.  SSH Keys are uploaded and generated on the left hand side under Project > Compute > Key Pairs


