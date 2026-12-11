# Campus Network – Troubleshooting and Configuration

## Overview

This practical activity introduces the design, configuration, troubleshooting and validation of a three-tier enterprise campus network using Cisco Packet Tracer.

You will be provided with a pre-built campus network topology and a set of baseline device configurations. The network has been intentionally configured with several faults. Your task is to investigate the network, identify configuration problems, restore connectivity and implement the required network services.

The practical simulates a basic network administration scenario in which an administrator inherits an existing network that requires troubleshooting and further configuration.

## Learning Objectives

By completing this practical, you should be able to:

- Identify the roles of core, distribution and access layers in a three-tier campus network.
- Interpret an existing network topology and device configurations.
- Troubleshoot connectivity problems using appropriate Cisco IOS commands.
- Configure and verify VLANs and trunk links.
- Configure inter-VLAN routing and basic IP connectivity.
- Implement basic network services such as DHCP.
- Apply basic network security using Access Control Lists (ACLs).
- Configure and verify wireless network access.
- Document configuration changes and testing results.

## Lab Environment

**Software:** Cisco Packet Tracer

**Provided resources:**
- Pre-built three-tier campus network topology (`.pkt` file).
- Baseline device configuration files (`.txt` files).
- Lab instructions and task requirements.

## Practical Tasks

### Task 1 – Understand the Topology
- Examine the supplied network topology.
- Identify the core, distribution and access layers.
- Identify routers, switches, end devices and wireless components.
- Review the supplied IP addressing information.

### Task 2 – Troubleshoot the Network
- Test connectivity between selected devices.
- Identify configuration errors affecting network connectivity.
- Use appropriate troubleshooting commands.
- Record identified faults and corrective actions.

### Task 3 – Configure Network Connectivity
- Configure and verify VLANs.
- Configure switch trunk links.
- Implement inter-VLAN routing.
- Verify end-to-end connectivity.

### Task 4 – Implement Network Services
- Configure DHCP services.
- Verify client IP address allocation.
- Test connectivity to relevant network services.

### Task 5 – Implement Basic Network Security
- Configure appropriate ACLs.
- Restrict selected network traffic according to the task requirements.
- Verify that permitted and denied traffic behaves as expected.

### Task 6 – Wireless Network Access
- Configure the wireless access network.
- Connect wireless clients.
- Verify wireless connectivity and access to required network resources.

## Evidence and Submission

Document your work in this folder. Include:

1. Updated Packet Tracer topology (`.pkt`).
2. Relevant device configurations.
3. Troubleshooting notes identifying the faults and their solutions.
4. Screenshots or command outputs demonstrating successful testing.
5. A brief summary of the completed work.

## Validation

Your final network should demonstrate:

- Successful connectivity between the required network segments.
- Correct VLAN and trunk configurations.
- Working inter-VLAN routing.
- Successful DHCP address allocation.
- Correct ACL behaviour.
- Functional wireless client connectivity.

Use appropriate verification commands such as `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip route`, `show access-lists` and `ping`.

## GitHub Workflow

Use GitHub to manage your practical work:

- Keep your `main` branch as the stable version of your work.
- Create a separate branch when working on this practical.
- Commit configuration changes and documentation regularly.
- Submit your completed work through a Pull Request for review.

**Remember:** Touch `main` with care!

