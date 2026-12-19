---
title: Azure Ops Skills
order: 2
description: 'Read-only Azure operations skills for Claude Code and GitHub Copilot: an RBAC auditor, a cost waste hunter, and RoastBot'
image:
tags: [ai-agents, claude-code, github-copilot, azure, finops, rbac, powershell]
repository_url: https://github.com/hosseinnassiri/azure-ops-skills
summary: Read-only RBAC auditor, waste hunter and RoastBot for Claude Code and Copilot.
---

## Overview

A set of AI agent skills that let Claude Code or GitHub Copilot audit an Azure environment safely. Every skill is strictly read-only: it never changes anything in Azure. Each writes its findings to a report folder, and any check it lacks permission for is marked "not assessed" instead of failing the run.

## Skills

* **RBAC auditor:** ranks risky or stale access across Azure RBAC and Entra ID, including privileged roles at broad scope, guest and orphaned assignments, over-privileged service principals and managed identities, wildcard custom roles, permanent (non-PIM) access, and expiring app secrets and certificates. Produces a markdown report and CSV.
* **Waste hunter:** scans a tenant, management group or subscriptions for 40 types of wasted spend, such as unattached disks, idle gateways, stopped-but-billing and oversized VMs, and underused reservations. It confirms idle resources with 30 days of metrics and ranks findings by estimated monthly savings.
* **RoastBot:** a deliberately rude FinOps auditor that sweeps Azure Resource Graph for waste, verifies each finding with read-only tools, and renders an HTML report with a "Wall of Shame". Also runs as a standalone Python agent.

Each skill documents the exact Azure and Microsoft Graph permissions it needs, so it can run under a least-privilege identity.
