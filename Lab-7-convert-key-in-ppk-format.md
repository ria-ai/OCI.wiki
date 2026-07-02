# convert key in ppk format

When we download a private SSH key it gets downloaded in the .key (PEM) format but for authentication to login to our instance using PuTTY we need private key in the .ppk (PuTTY Private Key) format. To change private key format to use with PuTTY we need PuTTYgen which is PuTTY Key Generator application.

# Log in in Server using Putty

1.Change Private key using “putty key gen" from type=key to .ppk format. 

2.Load they key 

3.then select save private key.In session give ip address or server and then in connection -> ssh -> auth -> Credentials -> browse private key for authentication then click Open.

4.Select file type as All Files (*.*) and select path to the private key

5.Select the private key which is shown in .key extension and click open

6.A Notice pop-up will appear click OK

7.In action pannel click on Save private key

8.A Warning pop-up will appear click Yes

9.To save enter file name without extension and click Save

10.Now bastian_server is ready to log in