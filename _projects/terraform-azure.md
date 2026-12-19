---
title: Terraform on Azure
order: 6
description: 'Provisioning Azure resources with Terraform and the AzureRM provider, authenticated with a service principal'
image:
tags: [terraform, azure, iac]
repository_url: https://github.com/hosseinnassiri/terraform-azure-sample
---

## Overview

An introduction to provisioning Azure infrastructure with HashiCorp Terraform and the AzureRM provider. It covers setting up Terraform on Windows, authenticating with a service principal through environment variables, and using input variables to keep subscription details out of the code.

## What it deploys

* A resource group with a generated name
* A storage account and a blob container
