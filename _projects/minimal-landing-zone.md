---
title: Minimal Azure Landing Zone
order: 12
description: 'A minimal hub landing zone in Bicep, based on the Cloud Adoption Framework, with logging, hub networking, Azure Firewall, private DNS and Entra ID point-to-site VPN'
image:
tags: [azure, landing-zone, bicep, iac, networking, github-actions]
repository_url: https://github.com/hosseinnassiri/azure-landing-zone
---

## Overview

A small-scale take on the core platform of the Cloud Adoption Framework's Azure landing zone architecture, written in Bicep and deployed with GitHub Actions. It provisions the shared foundation that workloads plug into, in the same order as an enterprise landing zone: logging first, then networking.

## What it deploys

* **Logging and monitoring:** a Log Analytics workspace and Application Insights
* **Hub network:** a virtual network with network security groups
* **Secure remote access:** a point-to-site VPN gateway that authenticates users with Microsoft Entra ID
* **Egress control:** Azure Firewall with parent and child firewall policies
* **Name resolution:** private DNS zones for private endpoints, linked to the hub, and an Azure DNS Private Resolver with inbound and outbound endpoints and a forwarding ruleset
* **Automation:** a GitHub Actions pipeline that deploys the Bicep templates
