# VPC Peering Setup — Step-by-Step Guide

This guide explains how to set up **VPC Peering** in AWS with two VPCs, each containing one public subnet and one EC2 instance.  

---

## Step 1 — Create Two VPCs
1. Go to **VPC Dashboard → Create VPC**  
2. Create **VPC 1**:
   - Name: `my-vpc-1`
   - CIDR: `15.0.0.0/24`
     <img width="1919" height="977" alt="Screenshot 2025-10-04 223231" src="https://github.com/user-attachments/assets/d0495111-4f8d-4dbd-afa9-67c9a55e2c40" />

3. Create **VPC 2**:
   - Name: `my-vpc-2`
   - CIDR: `20.0.0.0/24`  

<img width="1919" height="975" alt="Screenshot 2025-10-04 223253" src="https://github.com/user-attachments/assets/2be92d8a-0395-45e4-8e0c-a82c086ba8c1" />

---

## Step 2 — Create Subnets
1. Go to **VPC Dashboard → Subnets → Create Subnet**  
2. For **my-vpc-1**:
   - Subnet CIDR: `15.0.1.0/16`
   - Name: `vpc-1-subnet-1a`

     <img width="1919" height="972" alt="Screenshot 2025-10-04 223734" src="https://github.com/user-attachments/assets/88a40de7-999b-4d7b-bc96-8e6433a30adc" />

3. For **my-vpc-2**:
   - Subnet CIDR: `20.0.1.0/16`
   - Name: `vpc-2-subnet-2a`

     <img width="1919" height="974" alt="Screenshot 2025-10-04 223851" src="https://github.com/user-attachments/assets/e7a15bfd-dd5c-4d69-9774-f0d19859c24a" />


---

## Step 3 — Create Internet Gateways
1. Go to **VPC Dashboard → Internet Gateways → Create Internet Gateway**  
2. Create one IGW for each VPC:
   - Name: `vpc-1-igw` → Attach to `my-vpc-1`
   - Name: `vpc-2-igw` → Attach to `my-vpc-2`
<img width="1919" height="972" alt="Screenshot 2025-10-04 224313" src="https://github.com/user-attachments/assets/15d93917-16ad-44e1-943a-e9e639679da3" />

---

## Step 4 — Create Route Tables
1. Go to **VPC Dashboard → Route Tables → Create Route Table**  
2. Create one route table for each VPC:
   - Name: `vpc-1-route-table` → for `my-vpc-1`
   - Name: `vpc-2-route-table` → for `my-vpc-2`
<img width="1919" height="974" alt="Screenshot 2025-10-04 223324" src="https://github.com/user-attachments/assets/874ead3f-9b24-4206-9685-a20008da6544" />
<img width="1919" height="976" alt="Screenshot 2025-10-04 223421" src="https://github.com/user-attachments/assets/f67a88f7-c90b-4000-a915-c52109a1e608" />

     
3. Add routes:
   - For `vpc-1-route-table`:  
     ```
     Destination: 0.0.0.0/0 → Target: vpc-1-igw
     ```
     <img width="1919" height="973" alt="Screenshot 2025-10-04 224425" src="https://github.com/user-attachments/assets/824c1372-5e5e-43be-9f73-19becfe6b526" />

   - For `vpc-2-route-table`:  
     ```
     Destination: 0.0.0.0/0 → Target: vpc-2-igw
     ```
<img width="1919" height="974" alt="Screenshot 2025-10-04 224840" src="https://github.com/user-attachments/assets/a9e59a61-13b6-4ad0-aa0d-5fa461510781" />

---

## Step 5 — Associate Route Tables with Subnets
1. Go to each Route Table → **Subnet Associations → Edit subnet associations**  
2. Associate:
   - `vpc-1-route-table` → `vpc-1-subnet-1a`
   - `vpc-2-route-table` → `vpc-2-subnet-2a`
<img width="1919" height="974" alt="Screenshot 2025-10-04 223929" src="https://github.com/user-attachments/assets/e9ec8c26-c22f-4d53-b8fd-494ecd34e2b5" />

---

## Step 6 — Launch EC2 Instances
1. Go to **EC2 Dashboard → Launch Instance**  
2. Launch:
   - **Instance-1** in `vpc-1-subnet-1a`
   - <img width="1919" height="975" alt="Screenshot 2025-10-04 225815" src="https://github.com/user-attachments/assets/0fc6c424-2447-4768-963f-e9b57102839a" />

   - **Instance-2** in `vpc-2-subnet-2a`
   - <img width="1919" height="979" alt="Screenshot 2025-10-04 225949" src="https://github.com/user-attachments/assets/1f804efc-3390-44c2-b6e7-9a788885e7b7" />

3. Select Ubuntu AMI, configure security groups allowing SSH and HTTP access.
<img width="1919" height="977" alt="Screenshot 2025-10-04 225534" src="https://github.com/user-attachments/assets/94071243-f642-4b3c-b12d-7fb80a1fb8c2" />

<img width="1919" height="1032" alt="Screenshot 2025-10-04 230134" src="https://github.com/user-attachments/assets/d5c59975-3100-4374-9712-9e8cb0dcbbfd" />

<img width="1919" height="1026" alt="Screenshot 2025-10-04 230141" src="https://github.com/user-attachments/assets/218cd625-7f01-431b-8505-4e532e749cc9" />

---

## Step 7 — Create VPC Peering Connection
1. Go to **VPC Dashboard → Peering Connections → Create Peering Connection**  
2. Fill details:
   - Requester: `my-vpc-1`
   - Accepter: `my-vpc-2`

     <img width="1919" height="976" alt="Screenshot 2025-10-04 230318" src="https://github.com/user-attachments/assets/288c26b5-de81-4271-9b73-a9b9eafe7b55" />

3. Click **Create**  
4. Go to **Peering Connections** → Select the peering → **Accept**  
<img width="1919" height="974" alt="Screenshot 2025-10-04 230345" src="https://github.com/user-attachments/assets/2cae3878-1df5-4b4c-b5bb-0675cea25888" />

---

## Step 8 — Update Route Tables for Peering
1. Go to **Route Tables → vpc-1-route-table**:


Destination: 20.0.0.0/24 → Target: <Peering Connection ID>
2. Go to **Route Tables → vpc-2-route-table**:

Destination: 15.0.0.0/24 → Target: <Peering Connection ID>

<img width="1919" height="974" alt="Screenshot 2025-10-04 230600" src="https://github.com/user-attachments/assets/94958270-951e-42c0-b59b-b9b5e0351b10" />

---

## Step 9 — Test Connectivity
1. SSH into **Instance-1**  
2. curl **Instance-2** private IP:

3. SSH into **Instance-2**  
4. curl **Instance-1** private IP  

If pings succeed → **VPC Peering is working** ✅  

<img width="1919" height="1079" alt="Screenshot 2025-10-04 230807" src="https://github.com/user-attachments/assets/1b52c44d-ea50-4ffa-9110-6f4e4c16a585" />

---

## Step 10 — Cleanup
Delete in this order:
1. Terminate EC2 instances  
2. Delete VPC Peering connection  
3. Remove route table associations  
4. Delete route tables  
5. Delete subnets  
6. Detach and delete internet gateways  
7. Delete VPCs  

---

⚡ This architecture allows two public subnets in different VPCs to communicate privately via **VPC Peering** while both still have internet access.

## AUTHOR : SUYASH DAHITULE
