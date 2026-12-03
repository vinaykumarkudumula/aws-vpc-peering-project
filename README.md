# AWS VPC Peering Connection Project

## Project Overview

This project demonstrates private network communication between two separate Amazon Virtual Private Clouds (VPCs) using an AWS VPC Peering Connection.

The objective is to allow EC2 instances in separate VPCs to communicate through their private IP addresses.

## Architecture

![AWS VPC Peering Architecture](AWS%20VPC%20Peering%20Architecture%20Infographic.png)

| Component | VPC 1 | VPC 2 |
|---|---|---|
| VPC Name | My-VPC-1 | My-VPC-2 |
| CIDR Block | 10.0.0.0/16 | 10.1.0.0/16 |
| EC2 Instance | My-VPC-1-Web-Server | My-VPC-2-Web-Server |
| Private IP | 10.0.1.212 | 10.1.0.72 |

**Peering Connection ID:** `pcx-096558f8d795fdc68`

**Peering Status:** Active

## AWS Services and Technologies

- Amazon VPC
- Amazon EC2
- VPC Peering
- Route Tables
- Security Groups
- Internet Gateway
- Amazon Linux 2023
- GitHub and Markdown

## Implementation Steps

1. Created two VPCs with non-overlapping CIDR blocks.
2. Created subnets in both VPCs.
3. Launched an EC2 instance in each VPC.
4. Created and accepted the VPC Peering Connection.
5. Configured route tables to route traffic between the VPCs.
6. Configured security groups to allow required network traffic.
7. Tested private connectivity using Linux ping commands.

## Route Table Configuration

### VPC 1

- `10.0.0.0/16` → Local
- `10.1.0.0/16` → VPC Peering Connection

Route Table: `rtb-04489977628f6549f`

### VPC 2

- `10.1.0.0/16` → Local
- `10.0.0.0/16` → VPC Peering Connection
- `0.0.0.0/0` → Internet Gateway

Route Table: `rtb-058780561bf17b470`

## Connectivity Testing

### VPC-2 to VPC-1

Executed from the VPC-2 EC2 instance:

```bash
ping -c 4 10.0.1.212
```

**Observed result:**

```text
4 packets transmitted
4 received
0% packet loss
```

![VPC-2 to VPC-1 Connectivity Test](vpc2-to-vpc1-connectivity-test.png)

### SSH Port Connectivity

Executed from VPC-2:

```bash
timeout 5 bash -c '</dev/tcp/10.0.1.212/22' && echo "SSH PORT OPEN" || echo "SSH PORT NOT REACHABLE"
```

**Observed result:** SSH PORT OPEN.

SSH authentication was not successful. Reverse-direction ping testing has not yet been completed.

## Project Outcome

Successfully established an Active VPC Peering Connection and demonstrated private IP communication from VPC-2 to VPC-1 with zero packet loss.

## Troubleshooting and Challenges

- Investigated EC2 Instance Connect access issues with the VPC-1 instance.
- Identified an SSH authentication problem despite successful TCP port connectivity.
- Configured ICMP security group permissions for private connectivity testing.
- Used Linux networking commands to validate connectivity.

## Skills Demonstrated

- **Cloud:** AWS
- **Networking:** VPC, Subnets, CIDR, VPC Peering
- **Compute:** EC2, Amazon Linux
- **Network Configuration:** Route Tables, Internet Gateway
- **Security:** Security Groups, SSH, ICMP
- **Troubleshooting:** Ping and TCP port connectivity testing
- **Documentation:** GitHub, Markdown

## Key Learnings

- Configuring private communication between separate AWS VPCs.
- Managing routes through VPC Peering.
- Configuring security groups for network traffic.
- Troubleshooting network and SSH connectivity.

## Future Improvements

- Verify connectivity in the reverse direction.
- Configure AWS Systems Manager for secure instance access.
- Explore Infrastructure as Code using Terraform.

## Conclusion

This project provided practical experience in AWS cloud networking, EC2 deployment, VPC Peering, route table configuration, security groups, and network troubleshooting.

**Project Status:** Core connectivity demonstrated; reverse-direction verification pending.
