---
title: Publish / Subscribe with Docker
order: 10
description: 'A publish / subscribe messaging template in .NET with MassTransit, RabbitMQ and MongoDB, run locally with Docker Compose'
image:
tags: [.net, docker, docker-compose, rabbitmq, masstransit, mongodb]
repository_url: https://github.com/hosseinnassiri/MessagePublisherSubscriber
---

## Overview

A ready-to-use template for the publish / subscribe pattern in .NET. Publishers raise events without knowing who consumes them, and RabbitMQ delivers each event to every interested subscriber asynchronously. Publishers and consumers stay decoupled, can scale and be deployed independently, and never block waiting on each other.

The whole system runs locally with Docker Compose: RabbitMQ (with its management UI), MongoDB, the publisher API and the message processor.

## What it demonstrates

* **MassTransit** as the message bus abstraction over RabbitMQ, with shared message contracts
* **Publishers:** a console publisher and an ASP.NET Core Web API with Swagger
* **Subscriber:** a .NET worker service with message handlers, plus receive and consume observers for monitoring the pipeline
* **Persistence:** MongoDB through MassTransit's MongoDB integration
* **Structured logging** with Serilog
* **Containerization:** Dockerfiles and a Compose file with a shared network and persistent volumes
