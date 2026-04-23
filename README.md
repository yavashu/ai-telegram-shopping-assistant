# AI Telegram Shopping Assistant

This project implements a Telegram-based AI assistant that allows users to search for products using natural language queries. It supports both text and voice input and returns structured product recommendations.

## Overview

The assistant is designed to simplify product discovery by handling search, filtering, and response generation within a single workflow. It processes user queries, fetches product data from external sources, and returns relevant results directly in Telegram.

## Features

- Text-based product search through Telegram bot  
- Voice input support with speech-to-text conversion  
- Real-time product data retrieval using scraping APIs  
- Filtering based on price, ratings, and relevance  
- Structured response format (product name, price, rating)  
- Conditional workflow handling for text and audio inputs  

## Workflow

1. User sends a message (text or voice) via Telegram  
2. Message type is detected (text or audio)  
3. Audio messages are converted to text using a speech-to-text API  
4. Query is processed using an LLM API  
5. Product data is fetched using external APIs  
6. Filtering and ranking logic is applied  
7. Results are formatted and sent back to the user  

## Tech Stack

- Python  
- n8n (workflow automation)  
- Telegram Bot API  
- LLM APIs (Gemini / Claude)  
- Whisper API (speech-to-text)  
- REST APIs  

## Use Cases

- Quick product search without browsing multiple sites  
- Voice-based shopping queries  
- Automated product recommendation systems  

## Status

Work in progress. Core functionality is implemented, with improvements ongoing.

## Future Work

- Add support for more product sources  
- Improve ranking and recommendation logic  
- Add user preference-based personalization  
- Build a simple UI/dashboard for interaction  
