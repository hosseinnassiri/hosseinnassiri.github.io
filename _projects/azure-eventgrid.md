---
title: Publish / Subscribe with Azure Event Grid
order: 8
description: 'Implementing the publish / subscribe pattern in .NET Core with Azure Event Grid custom topics'
image:
tags: [.net, azure, event-grid, azure-functions, event-driven]
repository_url: https://github.com/hosseinnassiri/azuresamples-eventgrid
---

## Overview

A cloud-native take on the publish / subscribe pattern using Azure Event Grid custom topics. An ASP.NET Core Web API publishes events to a topic, and an event subscription delivers them to an Azure Function that handles them. Subscriptions can filter events, so each handler receives only the ones it cares about.

## What it covers

* Event Grid concepts: events, sources, topics, subscriptions and handlers
* Creating a custom topic and subscriptions with PowerShell and the Az module
* Publishing events from an ASP.NET Core API
* Handling events in an Azure Function
* Pointers on authenticating event delivery to webhook handlers
* Event Grid's pay-per-event pricing model
