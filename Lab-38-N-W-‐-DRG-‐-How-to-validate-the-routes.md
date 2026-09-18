# N/W - DRG - How to validate the routes

Navigate through the burger menu to Networking proceed to Customer Connectivity then select Dynamic Routing Gateway

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 9 34 35 AM" src="https://github.com/user-attachments/assets/c059277d-cb24-40d1-8f52-ebdfa9adcb8d" />

and open HUB-SPOKE-DRG [Hub_to_spoke drg]

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 9 36 45 AM" src="https://github.com/user-attachments/assets/5969d1f8-4c69-4041-bb7f-9dcd94678c3f" />

Within the DRG, a VCN attachment is established and linked. Consequently, the DRG automatically generates a route table for the VCN, as illustrated below

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 9 38 56 AM" src="https://github.com/user-attachments/assets/2233e487-54e8-445b-8dd8-dcf9d78f24af" />

Click on Get all route rules

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 9 42 41 AM" src="https://github.com/user-attachments/assets/0425436e-24e1-45d6-a596-8d28a85dc495" />

When reviewing the Route tables, it is observed that they encompass all the subnets, even though the VCN has already been attached

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 9 45 17 AM" src="https://github.com/user-attachments/assets/6a778114-3c94-4c63-b640-4bca290bdd58" />

Adding a new subnet to the Spoke VCN will automatically update the Route tables. To confirm this, a Private Subnet is being created within the Spoke VCN for validation purposes.

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 10 11 47 AM" src="https://github.com/user-attachments/assets/8f8cb3ac-eb8e-46c9-8039-c54f561e9c97" />

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 10 13 25 AM" src="https://github.com/user-attachments/assets/3eb36688-cd30-47de-a15c-496b68d5fc0c" />

<img width="1440" height="900" alt="Screenshot 2026-09-17 at 10 15 05 AM" src="https://github.com/user-attachments/assets/21a6a4c0-696a-41cd-b25d-bfe72f15ea3e" />

When I created private subnet inside spoke vcn and click Refresh Table in DRG auto-generated route table it didn't update rules for new subnet because it already have route rules for vcn which we can see that cidr is /16 no /24 due to which OCI don't prefer to add route rules for specific subnets.

<img width="1440" height="900" alt="Screenshot 2026-09-18 at 10 24 09 AM" src="https://github.com/user-attachments/assets/a14bba81-3247-4613-a800-2f9dadaff3ce" />









