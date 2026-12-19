---
title: Using Azure Storage Account
order: 11
description: 'An ASP.NET Core API that uploads, downloads and lists files in Azure Blob Storage, authenticated with an Entra ID app registration'
image:
tags: [.net, azure, azure-storage, blob, entra-id]
repository_url: https://github.com/hosseinnassiri/azuresamples-storage
---

## Overview

A small ASP.NET Core Web API that uses an Azure Storage Account as a file store. It exposes endpoints to upload, download and list files kept as blobs in a storage container, and can run anywhere, on-premises or in the cloud.

The API authenticates to Azure with an Entra ID (Azure AD) app registration using the OAuth 2.0 client credentials flow. Its service principal is granted a role scoped only to the target storage account, so the app can reach nothing else in the subscription.

## What it demonstrates

* **Blob storage operations** from .NET: upload, download and list
* **Entra ID app registration** with a service principal for app-to-Azure authentication
* **Least-privilege access:** a role assignment scoped to a single storage account
* **Scripted provisioning** of the resource group, storage account, container and app registration with PowerShell and the Az module
