# Azure VM Deployment

Deploying and connecting to a Windows Server virtual machine in Microsoft Azure, from resource group creation through remote login and teardown.

![Creating the virtual machine](screenshots/create-vm-page.png)

## Overview

This project walks through the full lifecycle of an Azure VM: provisioning, sizing, network access configuration, remote connection, and cleanup. The goal was to get comfortable with Azure's VM provisioning flow and understand the tradeoffs at each step (VM size, RDP access, public IP).

## What was configured

- Created a dedicated resource group to contain all VM resources
- Selected a Windows Server 2019 Datacenter image
- Chose a VM size (B2s) balancing cost and performance for a lab environment
- Configured a username/password and enabled RDP access for remote login
- Deployed the VM and validated successful provisioning
- Connected to the VM via RDP using its public IP address and logged in
- Disconnected and deleted the resource group to tear down all associated resources cleanly

![Selecting VM size](screenshots/select-vm-size.png)

![VM overview page after deployment](screenshots/vm-overview.png)

![Logged into the VM — Server Manager dashboard](screenshots/logged-into-vm-server-manager.png)

## Tools & Technologies

- Microsoft Azure (Virtual Machines, Resource Groups)
- Windows Server 2019 Datacenter
- RDP (Remote Desktop Protocol)

## Key takeaway

Resource groups in Azure aren't just organizational — deleting one cleanly tears down everything inside it, which makes them a useful unit for lab environments you want to fully dispose of when done (no orphaned resources racking up cost).
