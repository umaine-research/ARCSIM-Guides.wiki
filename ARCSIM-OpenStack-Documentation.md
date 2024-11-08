Last Updated
2024-10-21
Notice

Images supplied by ARCSIM come pre-configured with fail2ban and the UFW firewall enabled.  Our default fail2ban and UFW default configurations are shown in the tables in their respective sections.  It will be necessary to open ports using both UFW and the OpenStack security groups and rules.  See the notes below about configuration for more details.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-f35b599c-7fff-6b6a-5147-67130a0ab96e"><h1 dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#222222;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Fail2ban Configuration</span></h1><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The default configuration applies only to SSH connections and exempts subnets controlled by the University to help avoid accidentally getting locked out of a VM.&nbsp; The default ban time is ten minutes after five attempts.&nbsp; The configuration is handled by </span><span style="font-size:11pt;font-family:'PT Mono',monospace;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/etc/fail2ban/jail.local</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> and all configuration changes should be made to this file so they don&rsquo;t get overwritten during updates.</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Subnet | Notes
-- | --
130.111.0.0/16 | Static physical IP address on campus
140.111.0.0/16 | Dynamic IP address from tempest wireless on campus
10.96.0.0/16 | Administration VPN
10.98.0.0/16 | Remote Access VPN

</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To add additional IP addresses to the ignore list, edit the line starting with ignoreip and append your desired IP address or subnet.&nbsp; The default ignoreip line is shown below for reference.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>