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

When people talk about AI these days, they're generally referring to systems like OpenAI's ChatGPT, Anthropic's Claude, or Google/DeepMind's Gemini. These are **generative AI** in that they generate new content given some existing content.  This is in contrast with **discriminative AI**, which is used to categorize and classify things (think image recognition and spam detection) and **predictive AI**, which will forecast future events from historical information. The AI we're focused on generate text. All kinds of text.  The big names in the AI race are Anthropic and their AI *Claude*, OpenAI and their AI *ChatGPT*, and Google's Deepmind and their AI *Gemini*.  There are others out there but these are generally representative of the current state of the art.

In its simplest form, a text generation AI takes some input text called a **prompt**, predicts what text is most likely to follow that prompt, and generates new, likely, text. This makes these systems inherently **probabilistic**, based on probability or likelihood, and often **non-deterministic**, they do not always produce the same outcome given the same input. Current systems are not solely based on a prompt. Instead, they maintain a general **context** that can include the prompt and other "conversation" history, rules for the AI, information about the background of the task, information about available tools, and more. From this complex *context* the AI determines likely text.

The current AI use a **large language model** (LLM) to determine what text to generate.  We'll get into more details about LLMs later. For now, we can think of this as a complex encoding of our language according to a very, very large collection of texts sourced from the internet and other sources. This text is broken up into **tokens**, which are small bits of text (think words, parts of words, etc.) that are treated as the atomic units of the language. This encoding includes some sense of the *semantic* meaning of these tokens as well as some sense of how that meaning is affected by context. To arrive at this encoding, model developers use **machine learning** where text is given to the system, a prediction is made, and then the encoding parameters are modified based on the quality of the prediction. Modern LLMs use a process called **self-supervised learning**, where they effectively block out tokens from a given sequence, predict what's missing, then check their prediction against the un-blocked text.  This is in contrast to **supervised learning**, where researchers use known input and output pairs (think learning to identify pictures of animals with labels saying what kind of animal is in the picture) or **unsupervised learning** where correct answers/predictions are unknown and other metrics of quality are used to determine success (think learning to identify safe foods to eat by eating them and seeing if you get sick or not).

The LLM core is the artificial intelligence. When people talk about models and **frontier models**, the models at the very cutting-edge, they are talking about a large language model that is trained to predict and generate tokens. How we use and experience these models is where we bump into the term **agent**.  An *intelligent agent* is a system that observes some problem, uses some intelligence, and then acts *autonomously* in order to achieve some goal. ChatGPT took the GPT model and put a basic chat interface about it. It gets some tokens from a user and figures out how best to respond.  By extending this system with other features, we've been able to build **agentic** systems from the LLM, chat core.

In technical computing work, we often turn to systems built with agentic coding in mind. These systems use the LLM core and extend them with an **agent loop** that builds in thinking, planning, and reasoning (drive by the LLM), tools that give the agent the ability to write, execute, and interpret the results of code and even our terminal commands, **context management** systems that modify and manage the LLM input, and an **agent harness** that helps orchestrate the whole process. Later we'll compare this system to a computer and hopefully gain some insight into what's happening behind our prompts. Now, let's stop and notice how this didn't all happen over night and see how the ideas behind this current era of AI have  been brewing for decades.

## A Very Brief Timeline of AI

* *A Logical Calculus of the Ideas Immanent in Nervous Activity.*, (McCulloch & Pitts, 1943)
* *Computing Machinery and Intelligence.* (Turing, 1950)
* *A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence* (McCarthy, Minksky, and Shannon. 1955)
* *The Perceptron: A Perceiving and Recognizing Automaton (Project PARA)*, (Frank Rosenblatt, 1957)
* *Learning representations by back-propagating errors.* (Rummelhart, Hinton & Williams, 1986)
* *A statistical approach to language translation.* (Brown, et. al. , 1988)
* *Backpropagation Applied to Handwritten Zip Code Recognition.* (LeCun, et. al., 1989)
* Deep Blue beats Kasparov (1997)
* *A Neural Probabilistic Language Model* (Bengio, et. al. 2000/2003)
* *Learning Multiple Layers of Representation* (Hinton, et. al. 2006)
* *Large-scale Deep Unsupervised Learning using Graphics Processors* (Raina, Madhavan, Ng, 2009)
* Watson wins Jeopardy! (2011)
* *Neural machine translation by jointly learning to align and translate.* (Bahdanau, Cho, and Bengio, 2014)
* AlphaGo beats Sedol (2016)
* *Attention Is All You Need.* (Vaswani, et. al, 2017)
* AlphaGoZero beats AlphaGo (2017)
* *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* (Devlin, et. al. 2018)
* *Improving Language Understanding by Generative Pre-Training* (Radford, et. al 2018)
* *Language Models are Few-Shot Learners.* (Brown, et.al 2020)
* *Training language models to follow instructions with human feedback* (Ouyant, et. al. 2022)


# Under the Hood of an AI


* Tokens are the "coin of the realm"
    * [NYT Visual Explainer on Tokens](https://www.nytimes.com/interactive/2026/09/09/technology/ai-token-cost.html)
* Token Semantics and Contextual Relationships are Learned through *Transformers*
    * [Cool Visual Explainer from Financial Times](https://ig.ft.com/generative-ai/)
* Agents are More than the LLM. They are systems organized in a fashion similar to computers.
    * *LLMs are the CPUs* - They produce "intelligence" based on information stored in their context windows.
    * *Context Windows are the Memory*  --  Buffer/Array of *Tokens* fed to LLM
    * *Files and databases are the Hard Drive* -- long term storage that can be added into context as/if needed
    * *Tools are the system calls and I/O peripherals* - The extend the basic abilities of the LLM
    * *The Agent-Loop is the Execution Runtime* - The Thought-Action-Observation Cycle
        * Thought - Break down problem (context) into steps. Make plans for each step. Plans include actions to take and which tools to use to achieve those actions.
        * Actions are executed through tools. Tool output is added to the context.
        * Plan success is evaluated. Evaluation is added to the context.
    * *The Agent Harness is the OS* - Interacts with Loop, Tool Interface, Context Management System.
