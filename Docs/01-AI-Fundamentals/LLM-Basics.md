# LLM Basics

## What is an LLM?

LLM stands for Large Language Model.

- Large -> trained on huge amounts of data.
- Language -> works with human language and programming languages.
- Model -> a trained neural network that predicts the next token.

### Examples

- GPT
- Claude
- Gemini

---

## ChatGPT vs GPT

```text
ChatGPT = Application

GPT = LLM Model
```

ChatGPT uses GPT to understand user input and generate responses.

| Application | Model |
|------------|---------|
| ChatGPT | GPT |
| Claude App | Claude |
| Gemini App | Gemini |

---

## What is GPT?

GPT stands for:

```text
Generative
Pre-trained
Transformer
```

GPT is a Large Language Model developed by OpenAI.

It generates responses by predicting the next most likely token based on the provided context.

---

## What is a Prompt?

A prompt is the input provided to an AI model.

A prompt consists of:

```text
Instructions
+
Context
+
Question
```

### Example

```text
Explain SQL Joins to a .NET Developer using SQL Server examples.
```

A better prompt usually produces a better response.

---

## What is a Context Window?

A Context Window is the amount of information an LLM can consider while generating a response.

It includes:

```text
Prompt
+
Chat History
+
Retrieved Information
+
Response
```

LLMs cannot process unlimited context.

Older information may be dropped when the limit is reached.

Think of it as the working memory of the model.

---

## What is Hallucination?

A hallucination occurs when an AI model generates information that sounds correct but is actually incorrect or fabricated.

### Reason

```text
LLMs predict likely text.

LLMs do not automatically verify facts.
```

### Example

```text
Who will win IPL in 2050?
```

The model may confidently generate an answer even though no such information exists.

---

## What is a Token?

A token is the smallest unit of text that an LLM processes.

LLMs do not process words or sentences directly.

Instead, they break text into smaller units called tokens.

### Examples

```text
Hello
```

may be a single token.

```text
Artificial Intelligence
```

may be split into multiple tokens.

Code is also converted into tokens before being processed.

### Why Tokens Matter

- LLMs process tokens, not words.
- Model limits are measured in tokens.
- AI API usage is charged based on tokens.
- Context windows are measured in tokens.

---

## Key Learnings

- ChatGPT is an application.
- GPT is an LLM.
- Claude and Gemini are also LLMs.
- LLMs generate responses by predicting the next token.
- Prompt quality directly affects response quality.
- LLMs have limited context windows.
- AI models can hallucinate.
- Generative AI includes text, image, audio, and video generation models.
- Tokens are the basic units processed by LLMs.

---

## My Understanding

- ChatGPT is an application that uses GPT.
- GPT is a Large Language Model.
- Prompts are a combination of instructions, context, and questions.
- Context Window is the working memory available to the model.
- Hallucinations happen because the model predicts text instead of verifying facts.
- Tokens are the units used internally by the model to process text.