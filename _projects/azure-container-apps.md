---
title: Azure Container Apps with Bicep
order: 5
description: 'Deploying containerized apps to Azure Container Apps with Bicep and GitHub Actions, authenticated with OIDC workload identity federation'
image:
tags: [azure, container-apps, bicep, github-actions, oidc, iac]
repository_url: https://github.com/hosseinnassiri/azuresamples-containerapps
short_title: Container Apps
summary: Deployed by GitHub Actions with OIDC, no stored secrets.
---

## Overview

A reference deployment for Azure Container Apps, Azure's serverless container platform. A GitHub Actions pipeline deploys the Bicep templates and signs in to Azure with OpenID Connect: a federated identity credential on an Entra ID app trusts tokens issued to a specific repository and environment, so no client secret is stored in GitHub.

## What it deploys

* A Container Apps managed environment connected to a Log Analytics workspace
* A reusable Bicep module for a container app, used to deploy two sample apps
* Images pulled from Azure Container Registry using a user-assigned managed identity
