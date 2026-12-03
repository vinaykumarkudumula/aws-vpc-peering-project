# aws-vpc-peering-project
AWS VPC Peering project demonstrating private communication between two Amazon VPCs using EC2 instances, route tables, and security groups.
# AWS VPC Peering Connection Project

## Project Overview

This project demonstrates how to establish private network communication between two separate Amazon Virtual Private Clouds (VPCs) using an AWS VPC Peering Connection.

The objective is to enable EC2 instances in separate VPCs to communicate using their private IP addresses without routing their inter-VPC traffic through the public internet.

## Architecture
![AWS VPC Peering Architecture](AWS%20VPC%20Peering%20Architecture%20Infographic.png)

Two VPCs were created with separate, non-overlapping CIDR blocks.

| Component | VPC 1 | VPC 2 |
|---|---|---|
| VPC Name | My-VPC-1 | My-VPC-2 |
| VPC CIDR | 10.0.0.0/16 | 10.1.0.0/16 |
| EC2 Instance | My-VPC-1-Web-Server | My-VPC-2-Web-Server |
| Private IP | 10.0.1.212 | 10.1.0.72 |

**VPC Peering Connection:** `pcx-096558f8d795fdc68`

**Peering Status:** Active

## AWS Services Used

- Amazon VPC
- Amazon EC2
- VPC Peering Connection
- Route Tables
- Security Groups
- Internet Gateway
- EC2 Instance Connect

## Implementation Steps

1. Created two separate VPCs with non-overlapping CIDR ranges.
2. Created subnets in both VPCs.
3. Launched an EC2 instance in each VPC.
4. Created a VPC Peering Connection between the two VPCs.
5. Accepted the peering connection request.
6. Updated the route tables to direct traffic to the opposite VPC through the peering connection.
7. Configured security group rules to permit the required network traffic.
8. Tested private communication using ICMP (ping).

## Route Table Configuration

### VPC 1

- Destination: `10.0.0.0/16` → Local
- Destination: `10.1.0.0/16` → VPC Peering Connection

Route Table ID: `rtb-04489977628f6549f`

### VPC 2

- Destination: `10.1.0.0/16` → Local
- Destination: `10.0.0.0/16` → VPC Peering Connection
- Internet default route configured through its Internet Gateway.

Route Table ID: `rtb-058780561bf17b470`

## Connectivity Testing
### Successful Connectivity Test

![VPC-2 to VPC-1 Ping Test](vpc2-to-vpc1-connectivity-test.png)

The private connectivity test was performed from the VPC 2 EC2 instance to the VPC 1 EC2 instance.

**Command:**

```bash
ping -c 4 10.0.1.212
```

**Observed Result:**

```text
4 packets transmitted
4 received
0% packet loss
```

### Additional Network Test

The SSH port connectivity test was also performed:

```bash
timeout 5 bash -c '</dev/tcp/10.0.1.212/22' && echo "SSH PORT OPEN" || echo "SSH PORT NOT REACHABLE"
```

**Observed Result:** SSH PORT OPEN

This confirms that TCP port 22 was reachable from VPC 2 to VPC 1. SSH authentication was not successful, and reverse-direction ping testing remains pending.

## Project Outcome

Successfully established an Active VPC Peering Connection between two AWS VPCs and demonstrated private IP communication from VPC 2 to VPC 1.

The project provided practical experience with:

- AWS networking fundamentals
- VPC and subnet configuration
- VPC Peering
- Route table management
- EC2 instance deployment
- Security group configuration
- Network connectivity troubleshooting

## Future Improvements

- Verify connectivity in the reverse direction.
- Configure and test secure administrative access to both EC2 instances.
- Add architecture diagrams and implementation screenshots.
- Explore infrastructure automation using Terraform.

## Troubleshooting and Challenges

During implementation, I encountered and investigated the following issues:

- **EC2 Instance Connect:** Browser-based SSH access to VPC-1 failed because of subnet and connection-access limitations.
- **SSH Authentication:** SSH port 22 was reachable from VPC-2, but login was denied due to missing SSH authentication credentials.
- **Network Connectivity:** Configured the required ICMP security group rule and verified private connectivity using ping.
- **Validation:** Successfully received 4 out of 4 ICMP packets from VPC-1, with 0% packet loss.

## Future Improvements

- Verify reverse-direction connectivity from VPC-1 to VPC-2.
- Configure reliable access using AWS Systems Manager.
- Explore infrastructure automation using Terraform.

## Conclusion

This project demonstrates the practical implementation of AWS VPC Peering and private communication between resources deployed in separate VPCs. It strengthened my understanding of cloud networking, routing, security groups, and troubleshooting.
## Skills Demonstrated

- **Cloud Platform:** Amazon Web Services (AWS)
- **Networking:** VPC, Subnets, VPC Peering, CIDR Blocks
- **Compute:** Amazon EC2, Linux (Amazon Linux 2023)
- **Network Configuration:** Route Tables, Internet Gateway
- **Security:** Security Groups, SSH, ICMP
- **Troubleshooting:** Ping Testing, SSH Port Connectivity Testing
- **Documentation:** GitHub, Markdown

## Key Learnings

- Configuring communication between isolated AWS VPCs.
- Establishing private network routes using VPC Peering.
- Managing inbound traffic through security groups.
- Troubleshooting network connectivity and SSH access.
- Validating connectivity using Linux commands.

**Project Status:** Core connectivity demonstrated; additional reverse-direction verification pending.
