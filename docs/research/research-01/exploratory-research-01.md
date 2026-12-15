# Exploratory Research 01

1) https://openai.com/index/harness-engineering/
2) https://developers.openai.com/cookbook/examples/agents_sdk/session_memory
3) https://www.anthropic.com/research/building-effective-agents
4) https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
5) https://www.anthropic.com/research/components-of-agent-memory
6) https://huggingface.co/docs/transformers/main/cache_explanation
7) https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production/

https://harness-guide.com/

actually so useful

## General Thought Model

AI = Artificial Intelligence
Machine learning is the study of training models to predict better

A language model uses deep learning, a subset of machine learning
"Transformer" is a structure for language models, layers of neural networks
That structure is then adjusted and manipulated in order to achieve different goals.
The model itself is a essentially a pile of numbers that go through various linear algebra calculations to produce the prediction.
These numbers are called "parameters"

A harness is the surrounding software that runs the model file.
It consists of various components, mainly being functionalities around tokenization, inference engine, and KV cache
When the prompter sends a prompt to the model, the tokenizer picks relevant context from previous contexts then combines with the prompt and converts them into tokens for the inference engine to process.
Inference engine is the processor, basically the engine that does all the given calculations effectively
KV cache is a massive cost saver for ai, since it reuses calculation results for the KV so that it only needs to be calculated once, then simply combine with the prompt itself. since every token generation is an iteration, KV cache saves the KV part of the QKV.
In that process, "attention" is used which is that made modern llms possible

Context engineering — treating context as a first-class system with its own architecture, lifecycle, and constraints. [7 Google]

Mostly what I will be doing is "context engineering", not harness engineering
since the output comes from the inference engine with a given input, all that's done before inputting in the inference engine is about persistent memory and all the goals I've stated. However, once that output is made, deciding what to do with it - write code, make calls, etc - is up to the harness, and is where it expands to there. 

## Non-considerables

If I were to experiment with different variables and extract the maximum performance of a model for my specific use, I wouldn't be tweaking any of the parameters mentioned in the general though model. This is primarily because most of them are already created as reliable and effeicient libraries that can be directly used and does not require further tweaking. These parameters or components include KV cache, inference engine, etc. There are already well made KV cache algorightms that are optimized to a sufficient level, alongside llama.cpp is the golden standard for inference engines therefore does not need any tweaking whatsoever.

## Context Engineering

Context engineering — treating context as a first-class system with its own architecture, lifecycle, and constraints.

[7 Google]
- Sessions, memory, and artifacts (files) are the sources– the full, structured state of the interaction and its data.
- Flows and processors are the compiler pipeline – a sequence of passes that transform that state.
- The working context is the compiled view you ship to the LLM for this one invocation.
