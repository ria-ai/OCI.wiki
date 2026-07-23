# Performance Monitoring and Alerting for CPU,Memory of instance
# Step by step guide:
1.Click on the burger menu then click compute then click instances.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 43 53 AM" src="https://github.com/user-attachments/assets/fb8d6759-9b42-46db-b088-439c382eabcf" />
2.Click on the server
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 50 06 AM" src="https://github.com/user-attachments/assets/40dfec7b-d0e2-4a66-a071-14cccff72a8a" />
a.Click on the details the click on more options then click on edit.
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 9 48 05 AM" src="https://github.com/user-attachments/assets/54cfce1a-6200-4814-b0cf-04251d318b9f" />
b.Increase the number of OCPU and memory
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 9 49 48 AM" src="https://github.com/user-attachments/assets/03203b05-27f0-47b9-a57e-4e39a23c5fcb" />
c.Click on Save changes
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 9 51 14 AM" src="https://github.com/user-attachments/assets/72f0e5f7-9a89-47d4-8f16-e277dbbd327c" />
d.Click on reboot instance
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 9 52 35 AM" src="https://github.com/user-attachments/assets/97d4022c-e9b4-4718-a6cc-3c8cbda9a47d" />
3.Click on monitoring then click on the three dots.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 10 57 38 AM" src="https://github.com/user-attachments/assets/162a1032-0456-428b-9528-10a49e065035" />
4.Then fill the basic details and creation mode must be basic mode.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 14 39 PM" src="https://github.com/user-attachments/assets/5b3ef4f6-18f8-44df-84db-9a4c648dfbdf" />
5.Fill up the metric description.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 17 17 PM" src="https://github.com/user-attachments/assets/179b7e9c-07a1-48b3-a8ef-daeb166d2552" />
6.Fill up Trigger rule 1
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 04 01 AM" src="https://github.com/user-attachments/assets/4502eb40-4fc5-4a18-b504-96923eca13d4" />
7.Click on Next.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 20 54 PM" src="https://github.com/user-attachments/assets/e9abb9a6-2178-41d1-9e12-1d915beb2ab2" />
8.Fill up Define alarm notification.We must select the root compartment because we created our topic in the root compartment.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 24 19 PM" src="https://github.com/user-attachments/assets/9ecfb284-e198-40f9-bd8b-e4ee659721ba" />
9.Select group notification and Send formatted messages
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 29 06 PM" src="https://github.com/user-attachments/assets/c58c7c61-59fc-429f-a4a4-a96e004d287b" />
10.Click on the Next
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 31 09 PM" src="https://github.com/user-attachments/assets/9b787339-5522-499d-b84f-69a5fe72dc23" />
11.Click on Create
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 33 11 PM" src="https://github.com/user-attachments/assets/56f6b01e-a21c-4000-a7de-4179b39d99b7" />
12.If we want to see our alarm we click on the burger menu then click on Observability & Management then click on alarm definition.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 39 02 PM" src="https://github.com/user-attachments/assets/92829448-5996-4892-a297-6aba2ecae22b" />
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 41 33 PM" src="https://github.com/user-attachments/assets/d9c30e47-457a-45c0-bb75-dd3ec38837b8" />
Steps for Memory Utilization:
1.Click on the three dots and select create an alarm.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 47 35 PM" src="https://github.com/user-attachments/assets/95966304-497c-4714-a554-defb320b6339" />
2.Fill up the basic details of Define alarm and always choose basic mode.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 53 14 PM" src="https://github.com/user-attachments/assets/b7c8e45e-b9e7-4934-9d6f-7f41af28b2ce" />
3.Fill up the Metric description
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 2 54 18 PM" src="https://github.com/user-attachments/assets/a3d6cfac-8169-4823-a96f-03b90fe8711a" />
4.Fill up Trigger rule 1
<img width="1440" height="900" alt="Screenshot 2026-07-23 at 10 05 55 AM" src="https://github.com/user-attachments/assets/89ebaea3-2ec0-4cdd-bbba-84bb21551625" />
5. Click on Next
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 09 54 PM" src="https://github.com/user-attachments/assets/2c969786-bb07-4069-b32c-461543cca5e8" />
6.Fill up Define alarm notifications and select the same compartment where we created the topic in here it is root compartment.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 12 54 PM" src="https://github.com/user-attachments/assets/8c20c1c7-1500-4961-9fb7-7d6eef6357d5" />
7.Select group notification on the Message grouping and Send formatted messages on the Message format.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 16 18 PM" src="https://github.com/user-attachments/assets/99cbd736-1bee-4ba0-9335-261746583c49" />
8.Click on the Next
9.Review all and click on Create
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 17 39 PM" src="https://github.com/user-attachments/assets/2b5a9528-96ce-4292-ba06-d518a4758188" />
10.Now we get
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 19 33 PM" src="https://github.com/user-attachments/assets/6a8ac622-8d93-40a5-ac24-33a0b2f726c8" />
11.To see the alarm we click on burger menu then click on Observability & Management then click on alarm definition.
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 21 51 PM" src="https://github.com/user-attachments/assets/1e5da2a0-f75f-4a1b-a8b2-493135d196a9" />
12.Then we can see our alarm
<img width="1440" height="900" alt="Screenshot 2026-07-18 at 3 22 47 PM" src="https://github.com/user-attachments/assets/6326f4ab-9fb4-480e-b64d-36aae27dac5b" />




