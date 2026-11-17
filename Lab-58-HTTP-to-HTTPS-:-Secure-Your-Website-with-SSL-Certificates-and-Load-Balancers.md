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
<img width="1440" height="900" alt="Screenshot 2026-11-16 at 3 55 29 PM" src="https://github.com/user-attachments/assets/e8462f79-51ac-4f1a-bc28-f93f1a7293e9" />

We need to provide the following details, ensuring that the alias is unique for each URL.

we can see one file is created named keystore.jks

<img width="1440" height="900" alt="Screenshot 2026-11-16 at 3 55 29 PM" src="https://github.com/user-attachments/assets/91e4057a-d1a6-4e17-b363-ede72a415d1a" />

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

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 4 36 22 PM" src="https://github.com/user-attachments/assets/f6a4e49a-9f27-4171-9772-906f5118fb31" />

<img width="1440" height="900" alt="Screenshot 2026-11-16 at 4 08 10 PM" src="https://github.com/user-attachments/assets/fde686e5-936e-42db-85cc-5b34257a3db7" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 4 38 15 PM" src="https://github.com/user-attachments/assets/44a16714-fef9-49b4-b6ea-1a6879b62ccb" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 5 03 08 PM" src="https://github.com/user-attachments/assets/0c928393-b345-4fb0-8ee7-efd0550c1bff" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 5 02 36 PM" src="https://github.com/user-attachments/assets/50d44cda-69ea-41d0-9f7c-ed3ca05a9439" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 5 06 17 PM" src="https://github.com/user-attachments/assets/76ceda37-320a-418e-a712-2226ad0d707e" />

```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 6 11 59 PM" src="https://github.com/user-attachments/assets/37ce54a2-204e-4f1c-9ff6-6fc60a036935" />

```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
```
<img width="1440" height="900" alt="Screenshot 2026-11-05 at 6 15 22 PM" src="https://github.com/user-attachments/assets/8a58545d-c604-4d2f-b8bb-b3d4d80107a8" />

```
cat keystore.pem
```
<img width="1440" height="900" alt="Screenshot 2026-11-06 at 6 08 36 PM" src="https://github.com/user-attachments/assets/42b02d79-4626-4cba-964d-8bc0ac3bd6ee" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 6 20 56 PM" src="https://github.com/user-attachments/assets/2ac264a6-cb51-4699-a8fa-8e916e9af70a" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 6 27 23 PM" src="https://github.com/user-attachments/assets/53782464-49ae-437a-b6e5-cae7aafb50fb" />

<img width="1440" height="900" alt="Screenshot 2026-11-06 at 6 21 10 PM" src="https://github.com/user-attachments/assets/13734490-378f-49ae-8012-86b6c554caec" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 8 56 59 PM" src="https://github.com/user-attachments/assets/9d419388-a233-4ef2-85ae-7704ba09d8ae" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 8 59 02 PM" src="https://github.com/user-attachments/assets/f49367bc-56a5-41aa-9668-1637fe1678e2" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 9 01 09 PM" src="https://github.com/user-attachments/assets/aa3b9875-fb08-4339-92f9-58a494b34b39" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 9 03 06 PM" src="https://github.com/user-attachments/assets/0a252a7c-6550-4d34-a1da-411dd71d95b5" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 10 59 14 PM" src="https://github.com/user-attachments/assets/52657b5e-9695-4a4b-afdf-629145915aa9" />

<img width="1440" height="900" alt="Screenshot 2026-11-05 at 11 00 10 PM" src="https://github.com/user-attachments/assets/02ba7bcf-382c-4e72-b295-8b8d87f7008d" />

<img width="1440" height="900" alt="Screenshot 2026-11-06 at 6 28 42 PM" src="https://github.com/user-attachments/assets/4b4d27a5-b646-4e35-8031-d8ea6c829d25" />

<img width="1440" height="900" alt="Screenshot 2026-11-17 at 12 04 46 AM" src="https://github.com/user-attachments/assets/1cee3549-7acb-4d99-8ad0-d1489e477828" />

























