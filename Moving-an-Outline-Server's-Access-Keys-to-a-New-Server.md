One workaround to move your Outline server without your users being notified about it is to use the domain name instead of the server IP. The following explains how to do it.
# Using Domain Name Instead of IP
1. After the Outline server was created and you created the keys, just replace the server IP with the domain name. The following is an example.
ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTM0zNE43MVZ3SHE2a0xt@45.1.99.29:17727/?outline=1  =>  ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTM0zNE43MVZ3SHE2a0xt@ns1.yourdomain.com:17727/?outline=1
2. Send the keys with domain names to the users.
# Moving the Server
In case your Outline server is detected by the repressive government and its IP is blocked, you can move the server to another IP address without your users even experiencing a glitch. Follow these steps.
1. Create a new Outline server.
2. Move the file from the old server to the new server using a SCP command.
```bash
scp /opt/outline/persisted-state/shadowbox_config.json user@NEW_SERVER_IP:/opt/outline/persisted-state/
```
3. Reboot the new server.
# Using the New Server in Outline Manager
Use the new server's IP in the API URL when you want to use the server on the Outline Manager app. The following shows an example of how to do it.
Old Server URL: `{"apiUrl":"https://**OLD_SERVER_IP:OLD_SERVER_PORT**/x0aHf-RnGMxrCQUDA","certSha256":"41EF5E0CD74697CBE65471257814BF8212FB7D00B87E1F25841A3951"}`
New Server URL: `{"apiUrl":"https://**NEW_SERVER_IP:OLD_SERVER_PORT**/x0aHf-RnGMxrCQUDA","certSha256":"41EF5E0CD74697CBE65471257814BF8212FB7D00B87E1F25841A3951"}`
