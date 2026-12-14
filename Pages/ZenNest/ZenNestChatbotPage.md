---
layout: inner
title: ZenNest Assistant
permalink: /ZenNest Chatbot/
ZenNest_project: 'ZenNestChatbot'
---
<h1 style="text-align: center;">ZenNest Assistant</h1>
<h4 style="text-align: center;">By Jason Pitts</h4>
<br>
<div style="text-align: center;">
{% if page.ZenNest_project != '' %}
    <a href="https://github.com/{{ site.github_username }}/{{ page.ZenNest_project }}" class="btn btn-default btn-lg"><i class="fa fa-github fa-lg"></i> View on GitHub</a>
{% endif %}
</div>
<br>

## Overview

ZenNest Assistant is a customer support chatbot for ZenNest, a fictional smart home company. It runs entirely on my own PC with a local language model, Qwen 3 14B through [Ollama](https://ollama.com), so there are no API keys or per-request costs.

The question behind the project: what is the best way to teach a general-purpose model about a product it has never heard of? I built and measured three approaches side by side.

<br>

![ZenNest Assistant results](/img/posts/ZenNestAssistant-1130x864.png)

<br>

## Results

All four setups answered the same 20 test questions: 17 about ZenNest products and policies, 1 the bot can't know, and 2 off-topic requests.

| Method | Correct | Score |
| --- | --- | --- |
| Prompt only | 6/20 | 30% |
| Fine-tuned | 6/20 | 30% |
| RAG | 20/20 | 100% |
| Fine-tuned + RAG | 20/20 | 100% |

- **RAG is what makes the answers correct.** Without it, the model invents prices, phone numbers and integrations, such as claiming Apple HomeKit support that ZenNest doesn't have. With it, every answer was correct.
- **Fine-tuning did not teach the facts.** A QLoRA run on 159 support conversations left the answers almost unchanged. Fine-tuning shapes tone and behavior far more than it stores exact facts.
- **The system prompt kept both models on topic.** Off-topic requests, like writing a poem, were declined either way.

<br>

## How it works

1. **Knowledge base:** `knowledge.txt` holds 60 short ZenNest facts, one per line, covering features, prices, support contacts and policies.
2. **Embeddings:** At startup, an embedding model (EmbeddingGemma 2) turns each fact into a list of numbers that captures its meaning.
3. **Retrieval:** For each question, the bot embeds the question and finds the 3 facts closest in meaning, using cosine similarity.
4. **Answer:** Those facts go to Qwen 3 along with the question, so the answer comes from the knowledge base instead of a guess. If the facts don't cover it, the bot says it isn't sure and points the customer to support.

The system prompt lives in one shared file, so the chat app and the evaluation always use the same instructions.

<br>

## Evaluation

`eval.py` runs every test question through each setup and checks the answer for the details it must contain, like the right price or support URL. It saves every answer to a CSV and prints the results table above, so any change to the prompt, data or model can be measured instead of judged by feel.

Reviewing the saved answers mattered too. Automatic keyword checks can be fooled, and one early "pass" turned out to claim Siri support that doesn't exist.

<br>

## Fine-tuning

I fine-tuned Qwen 3 14B on my GPU with [Unsloth](https://unsloth.ai/), using QLoRA (training a small adapter on a compressed copy of the model) so a 14B model fits in 16 GB of VRAM. The first runs taught useful lessons: one stopped after 3 steps, and one used too high a learning rate and broke the model's output. The final run trained for 3 epochs at a learning rate of 2e-4, then was exported to GGUF and loaded into Ollama for the evaluation.

<br>

## Project history

ZenNest started in 2024 as a tutorial on fine-tuning GPT-3.5 through the OpenAI API, with an assistant named Sarah. In 2026 I rebuilt it around local models: I cleaned up the training data, added the knowledge base and RAG, and added the evaluation to measure each approach.

<br>

## Built with

Python, Ollama, Qwen 3 14B, EmbeddingGemma 2, Unsloth (QLoRA), GitHub Issues and pull requests

<br>

View the code and setup steps on [GitHub](https://github.com/JasonPittsBusiness/ZenNestChatbot).
