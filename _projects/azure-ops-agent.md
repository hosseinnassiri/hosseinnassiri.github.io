---
title: Azure Ops Agent
order: 1
description: 'An AI agent that provisions, operates and maintains Azure workload landing zones, with policy-as-code guardrails and every change going through a pull request'
image:
tags: [ai-agents, langchain, azure, bicep, opa, github-actions, python]
repository_url: https://github.com/hosseinnassiri/azure-ops-agent
featured: true
tech: [LangChain, Bicep, OPA, Neo4j]
flow:
  - Request, in plain language
  - Orchestrator agent + specialist subagents
  - [OPA policy check, Pull request + review]
  - Deployed to Azure by GitHub Actions
---

## Overview

A deep agent (Python, LangChain deepagents) that provisions, operates and maintains Azure workload landing zones. It reads across the Azure estate but writes only to its own sandbox resource group and to Git: every real change to infrastructure is proposed as a pull request and deployed by the pipeline, never applied directly by the agent.

The project is a proof of concept in active development, with the architecture and delivery plan kept in the repository as the source of truth.

## Design

* **Infrastructure as Code:** Bicep with Azure Verified Modules as the only IaC, deployed as Deployment Stacks by GitHub Actions using OIDC (no stored credentials)
* **Guardrails:** OPA Rego policies that authorize every agent tool call and check every proposed Bicep change and what-if result, with tests and an exceptions process
* **Governance:** subscription-level Azure Policy assignments and budgets, a bootstrap layer for OIDC deploy identities and role assignments, and CODEOWNERS review
* **Agent landing zone:** Key Vault, a Service Bus alert queue, Microsoft Foundry models and Log Analytics
* **Knowledge and observability:** a Neo4j graph of the estate, Postgres for state, and Langfuse for tracing and evaluation
* **Monorepo layout:** agent code, prompts and skills, policies and workload Bicep side by side, so one pull request can change all of them together
