---
layout: page
title: COMP141 - Lecture Notes 10 - Artificial Intelligence
permalink: /teaching/COMP141/LectureNotes/10_ai_intro/
mathjax: true
---
**WORK IN PROGRESS**

# *There's Something Happening Here...*

*What it is ain't exactly clear.*

On November 30, 2022, [ChatGPT](https://openai.com/index/chatgpt/) was released to the public.  The ideas underpinning ChatGPT were not new. The capabilities of the system were.  Since that time, the technology has advanced *considerably*.  The pace is staggering. Where its going is uncertain. There are talks of **artificial general intelligence** (AGI), an artificial intelligence that matches or surpasses human ability across most if not all intellectual tasks, and even **artificial super intelligence** (ASI), an artificial intelligence that exceeds the ability of human experts. What does seem to be certain is that there's no going back. So, let's at least try to understand where we are, how we got here, and how we might make sense of what's to come.

## Goals

1. Know how the current generation of LLM-based AI compares to other AI technology.
2. Understand some of the historical context for the current generation of AI.
3. Develop a basic understanding of LLM-powered Agents and their current usage patterns.


## Objectives

1. Identify key moments and research leading to LLMs and the current state-of-the-art AI.
2. Compare and contrast current state-of-the-art AI to other AI systems, past and present.
3. Explain the role of tokens, embeddings, and transformers in LLMs.
4. Explain the basic architecture of current agent harnesses.
5. Identify, compare, and contrast prompting and prompt engineering techniques used in and with current LLM-powered AI.


# AI, LLMs, and Agents, Oh My!

AI has been a serious subject of study since the earliest days of modern computing, i.e. for the better part of a a century. Going back to antiquity, people have wondered and worried about humanities ability to produce a machine, something artificial, that could surpass our own abilities and possibly lead to our downfall. As a result, the phrase **artificial intelligence**, or AI, is quite loaded.

When people talk about AI these days, they're generally referring to systems like OpenAI's ChatGPT, Anthropic's Claude, or Google/DeepMind's Gemini. These are **generative AI** in that they generate new content given some existing content.  This is in contrast with **discriminative AI**, which is used to categorize and classify things (think image recognition and spam detection) and **predictive AI**, which will forecast future events from historical information. The AI we're focused on generate text. All kinds of text.

In its simplest form, a text generation AI takes some input text called a **prompt**, predicts what text is most likely to follow that prompt, and generates new, likely, text. This makes these systems inherently **probabilistic**, based on probability or likelihood, and often **non-deterministic**, they do not always produce the same outcome given the same input. Current systems are not solely based on a prompt. Instead, they maintain a general **context** that can include the prompt and other "conversation" history, rules for the AI, information about the background of the task, information about available tools, and more. From this complex *context* the AI determines likely text.

The


## A Very Brief Timeline of AI

*A Logical Calculus of the Ideas Immanent in Nervous Activity.*, (McCulloch & Pitts, 1943)
*Computing Machinery and Intelligence.* (Turing, 1950)
*A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence (McCarthy, Minksky, and Shannon. 1955) [Agent]
*The Perceptron: A Perceiving and Recognizing Automaton (Project PARA)*, (Frank Rosenblatt, 1957)
*Learning representations by back-propagating errors.* (Rummelhart, Hinton & Williams, 1986)
*A statistical approach to language translation." (Brown, et. al. , 1988)
*Backpropagation Applied to Handwritten Zip Code Recognition." (LeCun, et. al., 1989)
Deep Blue beats Kasparov (1997)
*A Neural Probabilistic Language Model* (Bengio, et. al. 2000/2003)
*Learning Multiple Layers of Representation* (Hinton, et. al. 2006)
*Large-scale Deep Unsupervised Learning using Graphics Processors* (Raina, Madhavan, Ng, 2009)
Watson wins Jeopardy! (2011)
*Neural machine translation by jointly learning to align and translate.* (Bahdanau, Cho, and Bengio, 2014)
AlphaGo beats Sedol (2016)
*Attention Is All You Need.* (Vaswani, et. al, 2017)
AlphaGoZero beats AlphaGo (2017)
*BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* (Devlin, et. al. 2018)
*Improving Language Understanding by Generative Pre-Training* (Radford, et. al 2018)
*Language Models are Few-Shot Learners.* (Brown, et.al 2020)
*Training language models to follow instructions with human feedback* (Ouyant, et. al. 2022)



# Under the Hood of an AI


* Tokens are the "coin of the realm"
    * NYT Visual Explainer on Tokens [https://www.nytimes.com/interactive/2026/09/09/technology/ai-token-cost.html](https://www.nytimes.com/interactive/2026/09/09/technology/ai-token-cost.html)
* Embeddings are the Machine Encoding of the *semantic* meaning of a token.
    * [Hugging Face Visual Explainer](https://huggingface.co/spaces/hesamation/primer-llm-embedding?section=what_are_embeddings?)
* Current (11/26) LLMs are largely built on Transformers
    * Cool Visual Explainer from Financial Times [https://ig.ft.com/generative-ai/](https://ig.ft.com/generative-ai/)
* Agents are More than an LLM
    * [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
    * *LLMs are the CPUs*
    * *Context Windows are the Memory*  --  Buffer/Array of *Tokens* fed to LLM
    * *The Agent-Loop is the Runtime* - The Thought-Action-Observation Cycle
        * Thought - Break down problem. Plan. decide on next steps (actions)
            * Chain-of-thought *Prompting Technique*
            * ReAct - (Think,act,observe) *Prompting Technique*
        * *Actions are the System Calls* - Use tools, get output
        * Observation - Reflect on tool responses.
    * *The Agent Harness is the OS* - Interacts with Loop, Tool Interface, Context Management System
