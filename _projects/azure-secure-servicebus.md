---
title: Secure Azure Service Bus
order: 4
description: 'An event-driven Azure Functions app behind Azure API Management, secured end to end with managed identities and Entra ID, deployed with Bicep and GitHub Actions'
image:
tags: [azure, service-bus, azure-functions, api-management, managed-identity, bicep, github-actions]
repository_url: https://github.com/hosseinnassiri/azuresamples-servicebus-functionapp
short_title: Secure Service Bus
summary: Functions behind API Management, secured with managed identities.
---

## Overview

A reference implementation of a secure, serverless messaging flow on Azure. Clients publish messages through Azure API Management, which authenticates each request with an Entra ID access token and forwards it to an Azure Service Bus queue. An Azure Function (.NET isolated worker) is triggered by the queue and archives each message to Blob Storage through an output binding.

No connection strings or secrets are stored in code or configuration: the Function App and API Management reach Service Bus, Storage and App Configuration through managed identities and Azure RBAC role assignments.

## What it demonstrates

* **API gateway security:** API Management policies that validate Entra ID JWTs against app registrations for the backend API and the client app
* **Identity-based connections:** managed identities for the Function App and API Management, with least-privilege role assignments in place of keys
* **Event-driven processing:** a Service Bus queue trigger with a Blob Storage output binding, plus an Azure Cosmos DB (MongoDB API) account provisioned for a second output
* **Centralized configuration:** Azure App Configuration for application settings
* **Network isolation:** a virtual network with private DNS zones
* **Observability:** Application Insights and a Log Analytics workspace, with API Management diagnostics
* **Infrastructure as Code:** modular Bicep (networking, monitoring, integration, app, API Management, configuration, database) deployed by a GitHub Actions pipeline
