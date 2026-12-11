# Ansible Playbooks – Network Automation

## Overview

This folder contains Ansible playbooks developed to automate network configuration, deployment and validation tasks.

The practical activities introduce Infrastructure as Code (IaC) concepts and demonstrate how network administrators can use automation to configure and manage network devices consistently.

The initial exercises focus on automating network configurations in a ContainerLab environment, including the deployment and configuration of an eBGP-based leaf-spine topology.

## Learning Objectives

By completing these activities, you should be able to:

- Understand the fundamentals of Ansible and Infrastructure as Code.
- Understand Ansible inventories, playbooks, tasks and variables.
- Identify the differences between ad-hoc commands and playbook execution.
- Automate network device configuration.
- Use Ansible to configure routing protocols such as eBGP.
- Apply configuration changes consistently across multiple devices.
- Validate network configurations and connectivity.
- Organise and maintain reusable automation scripts using GitHub.

## Lab Environment

**Software and tools:**
- Ansible
- Ubuntu Linux
- Docker
- ContainerLab
- VS Code
- Git and GitHub
- Container-based network devices

## Folder Structure

```text
ansible/
│
├── README.md
│
├── inventory/
│   └── inventory.yml
│
├── playbooks/
│   ├── configure-interfaces.yml
│   ├── configure-ebgp.yml
│   └── verify-connectivity.yml
│
├── group_vars/
│   └── all.yml
│
├── host_vars/
│
├── templates/
│
├── files/
│
└
