---
title: ""
description: Principal Cloud Solution Architect in Montreal with 20+ years designing secure, governed Azure platforms, landing zones, DevSecOps and agentic AI for cloud operations.
---

# Principal Cloud Solution Architect | Azure Solutions Architect Expert

Principal Cloud Solution Architect with **20+ years** of experience designing and governing enterprise cloud platforms in regulated environments. Proven track record of establishing Azure landing zones, security baselines, and policy-driven governance aligned with NIST, CIS, PCI, SOC 2, and ISO 27001. Trusted advisor to engineering and security leadership, delivering scalable, secure, and cost-optimized cloud architectures with measurable business impact. Currently leading agentic AI initiatives that automate cloud operations end to end, with human-in-the-loop and policy-as-code guardrails.

[LinkedIn]({{ site.linkedin_url }}) · [GitHub](https://github.com/{{ site.github_username }}) · Montreal, QC, Canada

## Career Highlights

{% for highlight in site.highlights %}
* {{ highlight }}
{% endfor %}

## Technical Skills

{% for skill in site.skills %}
* **{{ skill.area }}:** {{ skill.details }}
{% endfor %}

## Experience

### Principal Cloud Solution Architect, Dayforce
*Montreal, Canada · Sep 2025 – Present*

* Leading the design of next-generation, cloud-native architecture for a large-scale multi-tenant SaaS platform on Azure Kubernetes Service (AKS), ensuring scalability, resilience, and operational efficiency
* Architected and led an agentic AI proof of concept for autonomous Azure operations: an orchestrator agent directing 6 specialised subagents (estate analysis, landing zone vending, Bicep authoring, verification, drift and compliance, incident triage), built on LangGraph, Model Context Protocol (MCP), and Microsoft Foundry
* Designed the agent to vend a complete workload landing zone (resource groups, networking, identities, RBAC, budgets, policy, and GitHub environments) from a single plain-language request, and to promote infrastructure changes from sandbox through prod with no manual Bicep edits
* Engineered enterprise-grade guardrails for AI agents with write access: least-privilege managed identities, OPA policy-as-code authorisation of every tool call, and human-in-the-loop approval gates before production
* Built an AI FinOps agent that analyzes Azure consumption, identifies cost-saving opportunities such as idle and oversized resources, and recommends optimizations to engineering teams
* Defined and led the application landing zone architecture for the migration of on-premises data centers to AWS, contributing to approximately $20M USD in cost savings

### Senior Manager of Architecture & Development, Maples Group
*Montreal, Canada · Oct 2016 – Sep 2025*

Led enterprise technology transformation through cloud modernization and platform engineering across a global financial services organization. Managed a $20M engineering budget.

* Led modernization of legacy platforms to Azure-native architectures, reducing infrastructure costs by up to 45% while improving scalability, availability, and operational transparency
* Established Azure landing zones and management group hierarchies aligned with the Azure Well-Architected Framework, enabling consistent governance, cost control, and operational resilience at scale
* Designed and enforced enterprise Azure security baselines using Microsoft Defender for Cloud, Azure Policy initiatives, and regulatory compliance dashboards aligned with NIST, CIS, PCI, SOC 2, and ISO 27001
* Built an enterprise DevSecOps program integrating security gates into CI/CD pipelines, reducing the vulnerability detection cycle from 45 days to 7 days
* Led SOC 2 Type II certification, establishing a security baseline that enabled SaaS expansion into healthcare and fintech markets
* Institutionalized Infrastructure as Code standards using Terraform and Bicep, reducing deployment timelines by up to 30%
* Established a Cloud Center of Excellence with standardized patterns, reducing infrastructure provisioning time from 4 weeks to 5 days
* Established enterprise data governance practices leveraging Microsoft Fabric, ensuring secure access, data quality, and compliance across cloud analytics platforms
* Directed and mentored cross-functional teams of 15+ engineers and architects, establishing a technical career ladder that enabled 3 internal promotions to Senior Architect

### Cloud Solution Architect, Orckestra
*Montreal, Canada · Nov 2015 – Oct 2016*

* Designed and deployed secure, high-availability Azure infrastructures for a SaaS e-commerce platform serving global clients
* Accelerated infrastructure provisioning by 50% through Infrastructure as Code automation and standardized templates
* Standardized CI/CD pipelines using Azure DevOps, ARM templates, and PowerShell DSC, improving deployment reliability and reducing configuration drift

### Solution Architect, Etelesolv
*Montreal, Canada · Oct 2014 – Nov 2015*

* Architected a multi-tenant SaaS/PaaS platform leveraging CQRS, Event Sourcing, and MongoDB, supporting 50+ enterprise clients
* Improved scalability and resiliency by 30% through optimized MongoDB sharding and architectural tuning

## Education

Bachelor's Degree (BSc) in Computer Engineering

## Languages

English (fluent), French (intermediate)

## Projects

{% assign projects = site.projects | sort: "order" %}
{% for project in projects %}
* [{{ project.title }}]({{ project.url }}): {{ project.description }}
{% endfor %}
