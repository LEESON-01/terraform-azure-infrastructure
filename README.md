# Terraform Azure Infrastructure

This project demonstrates how to provision basic Azure infrastructure using **Terraform (Infrastructure as Code)**.

## Infrastructure Created

The Terraform configuration deploys the following Azure resources:

- Resource Group
- Virtual Network
- Subnet

Architecture:

Resource Group  
└── Virtual Network  
    └── Subnet

## Technologies Used

- Terraform
- Microsoft Azure
- Azure CLI

## Terraform Files

provider.tf  
Configures the Azure provider.

resource_group.tf  
Defines the Azure Resource Group.

network.tf  
Creates the Virtual Network and Subnet.

## Deployment Workflow

Initialize Terraform:

terraform init

Preview infrastructure changes:

terraform plan

Deploy infrastructure:

terraform apply

Destroy infrastructure:

terraform destroy

## Purpose

This project demonstrates the use of **Terraform to provision cloud networking resources in Azure** and forms part of a cloud infrastructure learning portfolio.
