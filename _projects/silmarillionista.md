---
title: Silmarillion Agent (RAG + Knowledge Graph)
order: 3
description: 'A question-answering agent that combines vector search and a Neo4j knowledge graph, with an evaluation harness and regression gate'
image:
tags: [ai-agents, rag, langgraph, neo4j, knowledge-graph, llm-evals, python]
repository_url: https://github.com/hosseinnassiri/silmarillionista
short_title: Silmarillion Agent
summary: RAG plus a Neo4j knowledge graph, with evals and a regression gate.
---

## Overview

An unofficial, non-commercial fan project that answers questions about *The Silmarillion* with cited answers. It combines two kinds of retrieval: semantic search over the text in a vector store, and structured relationship queries (family trees, alliances, aliases) over a Neo4j knowledge graph extracted from the book.

## How it works

* **Ingestion:** the text is cleaned and chunked, then loaded into a Chroma vector store and used to extract entities and relationships into Neo4j
* **Agent:** a LangGraph agent routes each question to vector search, a graph query, or both, then synthesizes a cited answer
* **Graph queries:** LLM-generated Cypher, with hand-written Cypher templates as a fallback for known question shapes
* **Evaluation:** a 43-question test set scored with LLM-as-judge, currently at 93% routing accuracy and 4.49/5 answer quality, with a regression gate that fails the run if quality drops

Each tuning change, such as few-shot routing examples or cutting redundant LLM calls, was verified with a full evaluation re-run.
