---
title: Azure OpenAI with .NET
order: 5
description: 'C# console apps that use Azure OpenAI through the Azure SDK and Microsoft.Extensions.AI abstractions'
image:
tags: [.net, azure-openai, microsoft-extensions-ai, ai]
repository_url: https://github.com/hosseinnassiri/azure-ai-samples
---

## Overview

Two C# console applications showing how to call Azure OpenAI from .NET using the Azure SDK and the provider-neutral Microsoft.Extensions.AI abstractions.

* **Simple chat:** an interactive chat loop against a deployed GPT model
* **Summarize a file:** reads a file's content and asks the model for a summary

The apps authenticate with `DefaultAzureCredential` instead of API keys, with access granted through the Cognitive Services OpenAI User role, and keep configuration out of source control with .NET user secrets.
