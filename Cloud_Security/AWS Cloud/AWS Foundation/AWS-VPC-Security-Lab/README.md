# AWS VPC Security Lab

<p align="center">
  <img src="https://img.shields.io/badge/ICDFA-CCSE%20Programme-5C2D91?style=for-the-badge" alt="ICDFA programme" />
  <img src="https://img.shields.io/badge/AWS-VPC%20Networking-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS VPC networking" />
  <img src="https://img.shields.io/badge/Focus-Network%20Security-D73A4A?style=for-the-badge" alt="Network security" />
  <img src="https://img.shields.io/badge/Status-Lab%20Documentation-E3B341?style=for-the-badge" alt="Lab documentation" />
</p>

## Project overview

This lab explores how AWS networking components work together to create a controlled network environment. It covers VPC addressing, subnetting, route tables, an Internet Gateway, security groups, and connectivity review.

The project is part of my AWS practical work within the ICDFA Cloud Security Engineering programme and provides a foundation for the network-security decisions used in the architecture design work.

## Objectives

- Define a VPC address range and divide it into subnets.
- Understand how route tables determine traffic paths.
- Configure an Internet Gateway where internet connectivity is required.
- Use security groups to control permitted traffic.
- Review the relationship between routing and security controls.
- Record validation evidence and identify areas for further hardening.

## Environment

- Amazon VPC
- IPv4 CIDR addressing
- Subnets
- Route tables
- Internet Gateway
- Security groups
- AWS Management Console

## Architecture relationships

`VPC → Subnets → Route Tables → Internet Gateway`

Security groups provide stateful traffic controls for associated network interfaces. They do not replace route tables: routing determines the path, while security-group rules determine whether traffic is permitted.

## Design and security rationale

| Component | Purpose | Security consideration |
|---|---|---|
| VPC | Logical network boundary | Use planned, non-overlapping address space |
| Subnets | Divide the VPC into segments | Place resources according to exposure and trust requirements |
| Route tables | Control traffic paths | Avoid routes that create unintended internet reachability |
| Internet Gateway | Provide internet connectivity for eligible paths | Attach only where required and pair with deliberate routing |
| Security groups | Stateful resource-level traffic controls | Allow only required sources, ports, and protocols |

A subnet is not automatically private simply because it is named "private". Its effective routing configuration determines whether it has a route to an Internet Gateway. Likewise, an Internet Gateway attachment alone does not make every subnet publicly reachable.

## Implementation and review workflow

1. Plan the VPC CIDR range.
2. Create the VPC.
3. Create subnets within the address range.
4. Associate route tables with the intended subnets.
5. Attach an Internet Gateway if the lab requires internet connectivity.
6. Review security-group inbound and outbound rules.
7. Verify the intended connectivity paths.
8. Review the final configuration as one network design.

## Validation checklist

- [ ] VPC CIDR and subnet ranges do not overlap.
- [ ] Each subnet is associated with the intended route table.
- [ ] Default routes exist only where required.
- [ ] Internet-facing resources are intentionally placed and protected.
- [ ] Security-group rules are limited to required sources and ports.
- [ ] Unintended inbound paths are not permitted.
- [ ] Connectivity tests match the intended design.
- [ ] Screenshots or configuration exports are added as evidence.

## Evidence status

The repository currently contains this project documentation but does not contain the referenced console screenshots. Add genuine lab screenshots or configuration exports under `assets/` as the evidence is collected. No missing screenshots are represented as completed evidence.

Suggested evidence filenames:

- `01-vpc-overview.png`
- `02-vpc-configuration.png`
- `03-subnets.png`
- `04-route-table.png`
- `05-internet-gateway.png`
- `06-security-group.png`
- `07-connectivity-test.png`
- `08-final-architecture.png`

## Limitations and next steps

This is a learning lab, not a production network assessment. The next improvement is to add the actual address plan, route-table details, security-group rule matrix, and evidence from the lab. A later iteration can extend the design with private application and database subnets, VPC endpoints, flow logs, and controlled administrative access.

## References

- [Amazon VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)

## Author

**Angole Sharif Abubakar**  
Cybersecurity | Cloud Security Engineering

**Project status:** Lab documentation in progress; evidence and configuration details to be added.