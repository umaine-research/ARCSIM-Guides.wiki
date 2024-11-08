<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c6d98816-7fff-268f-1927-caf486a8b831"><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Last Updated</span></h1><p dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">2024-10-21</span></p><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#ff0000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Notice</span></h1><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#ff0000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Images supplied by ARCSIM come pre-configured with fail2ban and the UFW firewall enabled.&nbsp; Our default fail2ban and UFW default configurations are shown in the tables in their respective sections.&nbsp; It will be necessary to open ports using both UFW and the OpenStack security groups and rules.&nbsp; See the notes below about configuration for more details.</span></p><br /><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Fail2ban Configuration</span></h1><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The default configuration applies only to SSH connections and exempts subnets controlled by the University to help avoid accidentally getting locked out of a VM.&nbsp; The default ban time is ten minutes after five attempts.&nbsp; The configuration is handled by </span><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/etc/fail2ban/jail.local</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> and all configuration changes should be made to this file so they don&rsquo;t get overwritten during updates.</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Subnet | Notes
-- | --
130.111.0.0/16 | Static physical IP address on campus
140.111.0.0/16 | Dynamic IP address from tempest wireless on campus
10.96.0.0/16 | Administration VPN
10.98.0.0/16 | Remote Access VPN

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The default configuration only opens ports 22, 80, 443, and 3389 for SSH, HTTP, HTTPS, and RDP respectively.&nbsp; To add additional rules, use the following syntax by specifying either a service name for common services or the port number.&nbsp; Below is an example of allowing web traffic on port 80 using both methods.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sudo ufw allow http</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">OR</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sudo ufw allow 80</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To disable ufw, run</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sudo ufw disable</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To re-enable ufw, run</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">sudo ufw enable</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">More common configuration examples can be found at the link below and the ufw man page shows the full range of available command line options.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Common UFW Configuration Examples </span><a href="https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands</span></a></p><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Accessing OpenStack</span></h1><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The Rocky OpenStack cloud can be accessed at </span><a href="http://cloud.acg.maine.edu" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">cloud.acg.maine.edu</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.&nbsp; You should have received an email with your specific account information.&nbsp; It is strongly recommended that you change your password the first time you access the cloud.&nbsp;&nbsp;</span></p><br /><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Changing Your Password</span></h1><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This can be done after logging in by clicking on your user name in the top right hand corner of the screen and selecting Settings.&nbsp; This will take you to the settings screen.&nbsp; On the left hand side of the screen you will see a link to Change Password.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:356px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdnp3CUoEdmfgsFdWfOVuMCGVaVUCozH4mMeNx-bewxjCiAt2VLx70AJHmPrILn8DG73n6l6DcghtvhbkzKqMo0yjZK73o90P2Pp4naDu7fKPRlqCEM7Xu20NuHxBFgwHQ9UREcOFleUUnTTaIMoufI4kM?key=GqSpKVJW8GwHERwC__xe1w" width="624" height="356" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:207px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXelzP47cTSibdNKuPP1YWVM-qBBByQCD5mhClAy7_FZddFAc0kWzivLsFAZG97fshIUhGRNallzEKyLNs72YToicDjk3pJKWYkSQzP9I_wZ90lQUAk2CcpbcqXnx5bV2RlgKqiNJMm8PHAoA7Gri74hVsw?key=GqSpKVJW8GwHERwC__xe1w" width="624" height="356" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:185px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfpRF4JW70OkHboDvP69CwZ37VhF192aVjMMzsdzcIOLbTLkAS6sIUQ7qvJC0hpju55ibwbA9ar4MuuXjhTHYM4itioOtrVHxpcmhROIugjSVHxroPYHUSbMUtYlIIDbY0ZcIG-B_Qw675zdH6KvkuYOV4?key=GqSpKVJW8GwHERwC__xe1w" width="624" height="356" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Access and Security</span></h1><br /><h2 dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">SSH Keys</span></h2><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Many images use cloud-init to set an ssh key for a specific user when a new instance is launched.&nbsp; For many cloud images password login via SSH is disabled by default, which means that supplying a working key is required to login the first time.&nbsp; If you are using your own images, as opposed to the stock images that ARCSIM supplies, you&rsquo;ll likely need to have an SSH key setup in order to login to your VM.&nbsp; OpenStack allows you to upload a previously created SSH key or can generate new ones.&nbsp; SSH Keys are uploaded and generated on the left hand side under Project &gt; Compute &gt; Key Pairs</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:197px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdp6eLI5qoNa94qreMyhiVm3o9z9663-Xi6rqM4bTX0Oyr8wqZEuUwSjlSzPoRDitAh_lxhTUS29dSAcyt2kMieehVBHcycfmXoob4rH9sPerV7alGTbVPRNWliUssytK4kPPkcRQLKNvN327k4gpQSA1s?key=GqSpKVJW8GwHERwC__xe1w" width="624" height="356" style="margin-left:0px;margin-top:0px;" /></span></span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>Last Updated
2024-10-21
Notice

Images supplied by ARCSIM come pre-configured with fail2ban and the UFW firewall enabled.  Our default fail2ban and UFW default configurations are shown in the tables in their respective sections.  It will be necessary to open ports using both UFW and the OpenStack security groups and rules.  See the notes below about configuration for more details.

Fail2ban Configuration

The default configuration applies only to SSH connections and exempts subnets controlled by the University to help avoid accidentally getting locked out of a VM.  The default ban time is ten minutes after five attempts.  The configuration is handled by /etc/fail2ban/jail.local and all configuration changes should be made to this file so they don’t get overwritten during updates.

Subnet
Notes
130.111.0.0/16
Static physical IP address on campus
140.111.0.0/16
Dynamic IP address from tempest wireless on campus
10.96.0.0/16
Administration VPN
10.98.0.0/16
Remote Access VPN


To add additional IP addresses to the ignore list, edit the line starting with ignoreip and append your desired IP address or subnet.  The default ignoreip line is shown below for reference.

ignoreip = 130.111.0.0/16 141.114.0.0/16 10.96.0.0/16 10.98.0.0/16

To stop fail2ban, run

```sudo systemctl stop fail2ban```

To disable fail2ban from automatically starting at boot, run

```sudo systemctl disable fail2ban```

UFW Configuration

Port
Description
22
SSH
80
HTTP
443
HTTPS
3389
RDP


The default configuration only opens ports 22, 80, 443, and 3389 for SSH, HTTP, HTTPS, and RDP respectively.  To add additional rules, use the following syntax by specifying either a service name for common services or the port number.  Below is an example of allowing web traffic on port 80 using both methods.

sudo ufw allow http

OR

sudo ufw allow 80

To disable ufw, run

sudo ufw disable

To re-enable ufw, run

sudo ufw enable

More common configuration examples can be found at the link below and the ufw man page shows the full range of available command line options.

Common UFW Configuration Examples https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands
Accessing OpenStack

The Rocky OpenStack cloud can be accessed at [cloud.acg.maine.edu](http://cloud.acg.maine.edu/).  You should have received an email with your specific account information.  It is strongly recommended that you change your password the first time you access the cloud.  

Changing Your Password

This can be done after logging in by clicking on your user name in the top right hand corner of the screen and selecting Settings.  This will take you to the settings screen.  On the left hand side of the screen you will see a link to Change Password.







Access and Security

SSH Keys

Many images use cloud-init to set an ssh key for a specific user when a new instance is launched.  For many cloud images password login via SSH is disabled by default, which means that supplying a working key is required to login the first time.  If you are using your own images, as opposed to the stock images that ARCSIM supplies, you’ll likely need to have an SSH key setup in order to login to your VM.  OpenStack allows you to upload a previously created SSH key or can generate new ones.  SSH Keys are uploaded and generated on the left hand side under Project > Compute > Key Pairs