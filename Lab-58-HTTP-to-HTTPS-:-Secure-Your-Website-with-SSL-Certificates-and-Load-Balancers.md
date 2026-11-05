# HTTP to HTTPS : Secure Your Website with SSL Certificates and Load Balancers

# Step 1. Install Java

Note : (The tool we're using to generate the details for obtaining a certificate is Key Tool, a Java-based utility)

Login to your application server and install Java by using command
```
yum install java
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 1 47 43 PM" src="https://github.com/user-attachments/assets/e5a3d650-d09e-48a4-9775-86530907841a" />

# Step 2. Generate a Private key

Create a directory named keytool
```
mkdir keytool
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 1 49 42 PM" src="https://github.com/user-attachments/assets/f5e8e095-9367-4c25-979a-81b01f660f45" />

and navigate into it by running the command
```
cd keytool
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 1 52 08 PM" src="https://github.com/user-attachments/assets/66476f2d-033e-451d-b4d9-f788141a3a4c" />

Inside this keytool directory, we have to run this command
```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 1 55 57 PM" src="https://github.com/user-attachments/assets/e5ac9f28-5bac-4619-bd1a-a945505597d3" />

We need to provide the following details, ensuring that the alias is unique for each URL.

we can see one file is created named keystore.jks

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 10 42 PM" src="https://github.com/user-attachments/assets/f1f3f815-b2a0-49ae-a830-8e170f6f474e" />

Now we have to check the generated key so we have to run this command,
```
keytool -list -keystore keystore.jks
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 19 21 PM" src="https://github.com/user-attachments/assets/6af2bca9-02ce-46cb-b0e5-76e7ef1989ca" />

If we need more information about this file, we can execute the same command with the verbose option.
```
keytool -list -keystore keystore.jks -v
```

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 23 55 PM" src="https://github.com/user-attachments/assets/5375b203-c072-4655-8067-41ba6a0b372f" />

# Step 3 : Generate a CSR File

With the private key now generated, we'll use it to create a CSR (Certificate Signing Request) file. This final file must be provided to the certificate authority to obtain the certificate. Execute the following command to generate the CSR file
```
keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 31 16 PM" src="https://github.com/user-attachments/assets/a400ed31-366d-47bb-8334-89e31d2cb455" />

We can read this file by running cat command and copy its contents to a notepad for future use. To avoid copying any extra spaces, use Alt+Ctrl to select the content, ensuring that no spaces are included during the copy process
```
cat certreq.csr
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 34 39 PM" src="https://github.com/user-attachments/assets/48d2b8b5-2dcc-4778-b0a4-5bed0dbf048e" />

# Step 4: Generating a Certificate

Next, navigate to the certificate provider's website and log into your account.

Note: For testing purposes, we are using a free certificate provider. In a real-world scenario, we will utilize other certificate providers.

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 36 54 PM" src="https://github.com/user-attachments/assets/9f557440-bd58-4f00-
95e1-2b9c9aebf8f3" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 41 15 PM" src="https://github.com/user-attachments/assets/69b40622-c245-40b4-a950-2f35e2ae0c95" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 43 32 PM" src="https://github.com/user-attachments/assets/292c1df1-b2b9-41fa-b54b-62197abeab1f" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 44 14 PM" src="https://github.com/user-attachments/assets/8c917b64-421b-4837-b074-d80885adb211" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 48 05 PM" src="https://github.com/user-attachments/assets/de5701af-56f4-4d4a-8e2c-e69dc1339181" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 49 15 PM" src="https://github.com/user-attachments/assets/615feb9a-3831-4dc0-8fd8-95ebe171b473" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 51 17 PM" src="https://github.com/user-attachments/assets/82109f56-f8ee-48c6-b8e9-fd4f5495aaaf" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 2 53 11 PM" src="https://github.com/user-attachments/assets/d2f03395-b3ea-40ff-aabd-38f9221bc428" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 3 00 20 PM" src="https://github.com/user-attachments/assets/a2657e72-bef0-4155-9667-589cc89909c7" />

In the next step, domain verification is necessary. We will use the DNS method to verify it.

Ensure that a domain account is configured and you have bought a domain.















