# Google Cloud VPC Networking Lab

## Project Overview
This hands-on lab demonstrates the creation and configuration of a custom Virtual Private Cloud (VPC) using Google Cloud Shell.

## Tools and Technologies
- Google Cloud Platform (GCP)
- Google Cloud Shell
- gcloud CLI
- Virtual Private Cloud (VPC)
- IPv4 subnetting
- CIDR notation

## Network Configuration

| Resource | Configuration |
|---|---|
| VPC Name | labnet |
| Subnet Mode | Custom |
| Subnet Name | labnet-sub |
| Region | us-east1 |
| IPv4 Range | 10.0.0.0/28 |

## Implementation

### 1. Create a Custom VPC

```bash
gcloud compute networks create labnet --subnet-mode=custom
```

Custom mode allows administrators to manually configure subnets rather than having them automatically generated.

### 2. Create a Subnet

```bash
gcloud compute networks subnets create labnet-sub \
  --network labnet \
  --region us-east1 \
  --range 10.0.0.0/28
```

This creates a regional subnet with a defined private IPv4 address range.

### 3. Verify the VPC

```bash
gcloud compute networks list
```

### 4. Verify the Subnet

```bash
gcloud compute networks subnets list --network=labnet
```

## Skills Demonstrated
- Cloud network configuration
- Command-line administration
- Network segmentation
- IPv4 addressing and subnetting
- Cloud resource verification

## Training Environment
Google Cloud Cybersecurity Professional Certificate
## Lab Screenshots

### Custom VPC Creation
![Custom VPC Creation](vpc-creation.png)

### Subnet Creation and Network Verification
![Subnet Creation and Network Verification](subnet-and-network-verification.png)
