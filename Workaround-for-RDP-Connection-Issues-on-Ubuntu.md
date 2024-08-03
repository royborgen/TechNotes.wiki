# Workaround for RDP Connection Issues on Ubuntu

This workaround allows you to connect to an Ubuntu server via RDP. The issue is related to a certificate mismatch, where the hostname and domain in the certificate do not match the hostname and domain you're trying to connect to. By default, the certificate isn't trusted, as it's issued by GNOME. Setting the above option allows the connection to proceed despite the mismatch.

1. On your client, create a new RDP connection and save it. 
2. Edit the `.rdp` and change the value of `use redirection server name:i:0` to `1`, like so:
`use redirection server name:i:1`

**For a permanent server-side fix, you would need to replace the current certificate with one that correctly matches the hostname and domain.**
