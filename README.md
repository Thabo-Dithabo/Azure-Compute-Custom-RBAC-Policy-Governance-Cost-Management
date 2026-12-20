# Azure-Compute-Custom-RBAC-Policy-Governance-Cost-Management
Azure Compute, Custom RBAC, Policy Governance &amp; Cost Management


Azure Compute, Custom RBAC, Policy Governance & Cost Management


Project Overview

This project demonstrates end-to-end Azure Administration (AZ-104) governance and compute operations in Microsoft Azure (South Africa North). It covers deploying an Ubuntu 24.04 LTS virtual machine, enforcing least-privilege access via a custom RBAC role scoped directly to the VM, blocking untagged resource deployments with Azure Policy, validating modern disk encryption, and configuring proactive FinOps spending alerts.

Architecture Diagram
<img width="1243" height="698" alt="image" src="https://github.com/user-attachments/assets/87dcbaf0-ab2f-40f2-8e3d-b3f3740b6b38" />



Infrastructure & Governance Inventory


Component	Resource Name	Configuration / Details
Resource Group
	Tharong-RG-Project1	Region: South Africa North
Virtual Machine
	Tharong-ubuntu-VM	Ubuntu 24.04 LTS (Standard_DS1_v2), Zone 1, Public IP 4.222.185.188, Private IP 10.0.0.4
Virtual Network & NSG
	vnet-southafricanorth-1	Subnet 10.0.0.0/24 protected by Tharong-ubuntu-VM-nsg (SSH port 22 restricted)
Entra ID Test User
	tmanadmin@tharonglabs.com	Standard Entra ID user with zero directory roles assigned
Custom RBAC Role
	VM-Operator	Grants read, start, and restart actions on VMs without delete or Microsoft.Authorization access
RBAC Assignment Scope
	Tharong-ubuntu-VM	Scoped strictly to This resource (VM level) rather than the Resource Group or Subscription
Azure Policy
	Require Environment Tag	Built-in Require a tag on resources (Tag Name: Environment), scoped to Tharong-RG-Project1
Spending Budget
	Budget-Project	Monthly threshold of $100.00 USD on Tharong-RG-Project1 with email alerts at 80% ($80) and 100% ($100)

Infrastructure & Governance InventoryExport to Sheets

Implementation & Evidence Walkthrough


1. Compute & Network Deployment

• Created Tharong-RG-Project1 in South Africa North and deployed Tharong-ubuntu-VM (Ubuntu 24.04 LTS, Standard_DS1_v2) with SSH key-based authentication and a dedicated Virtual Network and NSG.


2. Least-Privilege Custom RBAC (VM-Operator)

• Authored a custom RBAC role VM-Operator with granular compute permissions:
	• Microsoft.Compute/virtualMachines/read
	• Microsoft.Compute/virtualMachines/start/action
	• Microsoft.Compute/virtualMachines/restart/action
	• Microsoft.Resources/subscriptions/resourceGroups/read
• Assigned VM-Operator to tmanadmin@tharonglabs.com strictly at the Tharong-ubuntu-VM (This resource) scope—preventing subscription-wide or resource-group-wide access.

• Least-Privilege Verification: Signed in as tmanadmin@tharonglabs.com in an Incognito browser session and confirmed the user could view and Restart Tharong-ubuntu-VM, while Stop, Delete, and Role Assignment actions remained disabled.

3. Tag Governance with Azure Policy

• Assigned the built-in policy Require a tag on resources (Assignment name: Require Environment Tag, Tag Name: Environment) to Tharong-RG-Project1.
• Enforcement Verification:
	• Attempting to deploy an untagged Storage Account (tman1908) inside Tharong-RG-Project1 failed Azure Resource Manager validation due to the missing Environment tag.
	• Adding the Environment tag immediately passed validation.


4. Disk Encryption Verification

• Audited Tharong-ubuntu-VM > Settings > Disks and verified Encryption at rest with a platform-managed key (Server-Side Encryption) is active on the OS disk.
• Key Architectural Distinctions:
	• Server-Side Encryption (SSE with PMK/CMK): Enabled by default on all Azure Managed Disks to encrypt data at rest transparently.
	• Encryption at Host: Encrypts temporary disks, OS/data caches, and host-to-storage data flows end-to-end—replacing legacy Azure Disk Encryption (ADE), which relies on guest-OS dm-crypt/BitLocker and is unsupported on newer Gen2/Trusted Launch distributions like Ubuntu 24.04 LTS.
	• Encryption in Transit: Protects data moving over the network via SSH (22/TCP) and TLS/HTTPS (443/TCP).

5. FinOps Budget & Alerting

• Configured Budget-Project at the Tharong-RG-Project1 scope for $100.00 USD / month, sending email notifications when actual spend reaches 80% ($80) and 100% ($100).

Cost Management & Cleanup

To prevent ongoing compute charges after verification, the virtual machine was deallocated via Azure CLI:
bash
az vm deallocate --resource-group Tharong-RG-Project1 --name Tharong-ubuntu-VM --no-wait
Use code with caution.

The proof of the VM creation

<img width="1030" height="527" alt="image" src="https://github.com/user-attachments/assets/e4591bf6-7eb4-47c5-adeb-a85674639b01" />

<img width="1000" height="499" alt="download" src="https://github.com/user-attachments/assets/30b0c096-3732-4543-a770-cac3a8fa5d93" />
<img width="1000" height="510" alt="download" src="https://github.com/user-attachments/assets/d1b5211d-ecd1-4862-b964-bd41f2408ea6" />

<img width="1000" height="511" alt="download" src="https://github.com/user-attachments/assets/28beb00f-4f4e-4423-896f-3f01a35ae7f4" />
<img width="1000" height="482" alt="download" src="https://github.com/user-attachments/assets/6ba65428-ee61-452b-9f52-86363205380b" />
<img width="1000" height="483" alt="download" src="https://github.com/user-attachments/assets/2fc96628-951b-49f2-b3d4-aea8c6f1ea14" />



