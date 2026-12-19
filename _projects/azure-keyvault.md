---
title: Azure Key Vault for On-Premises .NET Apps
order: 7
description: 'Using Azure Key Vault as a configuration provider for an on-premises .NET Core app, authenticated with a certificate'
image:
tags: [.net, azure, key-vault, entra-id, security]
repository_url: https://github.com/hosseinnassiri/azuresamples-keyvault
---

## Overview

Shows how an application running on-premises can keep its secrets in Azure Key Vault instead of configuration files. Managed identities aren't available outside Azure, so the app authenticates with an Entra ID app registration and a certificate instead of a client secret.

## What it demonstrates

* Creating a key vault and secrets with PowerShell and the Az module
* Generating a self-signed certificate and attaching it to an Entra ID app registration
* Granting the app access to the vault's secrets with a Key Vault access policy
* Loading Key Vault secrets through the .NET Core configuration system, so the app reads them like any other setting
