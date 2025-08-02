# AI Customer Support Agent

## Overview

This project implements an AI-powered customer support agent that:
- Classifies user queries into Technical, Billing, or General categories
- Analyzes the sentiment (Positive, Neutral, Negative)
- Generates a context-aware, personalized response
- Visualizes the decision flow using LangGraph

## Features

- LLaMA-3 70B model (via Groq) for high-quality response generation
- Modular design using LangGraph for traceable workflows
- Visual graph representation using Mermaid syntax
- Supports stateful data processing with TypedDict

## Methodology

1. **User Input:** Accepts a natural language query.
2. **Categorization Node:** Classifies the query into one of three categories using LLM prompts.
3. **Sentiment Node:** Analyzes the tone using another LLM prompt.
4. **Response Node:** Crafts a custom response based on the category and sentiment.
5. **StateGraph:** Each step is represented as a node in the LangGraph framework.
6. **Visualization:** Graph of flow is rendered for transparency and explainability.

## Installation

```bash
pip install langchain langchain_core langchain_community langgraph langchain-groq
