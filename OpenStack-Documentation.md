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


