# Generative AI

## How Generative AI Works

### Training and generation

- Generative AI learns patterns from training data and uses them to create content rather than assign a label or predict a value
- Language models split text into tokens (words, word parts, or punctuation) and represent them as embeddings (numeric vectors that capture relationships)
- A transformer uses **attention** to weigh relevant tokens. For example, "river" helps it interpret "bank" as land rather than a financial institution
- A language model generates text one token at a time. The same prompt can yield different responses because more than one continuation may be plausible

### Prompts and model configuration

- A system prompt tells the AI how to behave: "You are a tutor. Use plain language." A user prompt tells it what to do now: "Explain photosynthesis to a beginner in three bullets."
- Lower temperature generally makes output more predictable; higher temperature makes it more varied. Neither guarantees accuracy
- The **context window** limits input and output tokens combined. **Maximum output tokens** caps only the response

### Capabilities and limitations

- To describe a photo, choose a multimodal model that accepts images and returns text. To create an illustration, choose a model with image generation
- A hallucination is a plausible but incorrect or unsupported response. Verify important claims against reliable sources

## Identify an AI Model Based on Its Capabilities

- Start with the task: what goes in, and what should come out?
- **Generative AI** creates content, such as drafting a reply or generating an image
- **Classification** predicts a predefined category, such as spam or not spam
- **Regression** predicts a numeric value, such as a house price
- **Clustering** groups similar items without predefined labels, such as customers with similar shopping habits
- **Computer vision** analyzes images or video, such as locating objects in a photo
- **Natural language processing (NLP)** analyzes text, such as detecting sentiment in a review
- **Speech models** recognize speech from audio or synthesize speech from text
- Pre-built vs custom models:
    - Use a pre-built model when it already meets the task requirements, such as transcribing a clear recording
    - Consider a custom model when a pre-built model falls short on domain-specific data, such as recordings with specialized vocabulary. Test whether customization improves results
- Compare candidates on representative inputs. Balance output quality, response time, and cost for the task

## Model Deployment Options and Parameters

- A model deployment in Microsoft Foundry makes a selected model available for inference: an app sends input to an endpoint and gets the model's output
- Deployment options:
    - **Serverless API**: Azure hosts the model behind an API. Standard is pay-per-token; Provisioned reserves capacity for predictable throughput; Batch runs requests asynchronously
    - **Managed compute**: Foundry manages dedicated compute for supported open-source or custom models
    - **Self-hosted**: Run a compatible model locally or on a VM or in a container when you need more control and can manage the infrastructure
- Workload requirements:
    - Use **real-time inference** when users are waiting, such as in a chat app; use **batch inference** for work that can finish later, such as summarizing thousands of records overnight
    - Check latency (how quickly each request responds) and throughput (how much work the deployment can handle over time). Reserve capacity when sustained traffic needs predictable throughput
- Inference parameters control how the model generates a response:
    - Temperature adjusts how strongly the model favors likely tokens. Lower values generally make outputs more predictable
    - Maximum output tokens caps the length of the generated response
    - Top-p (nucleus sampling) limits choices to the most likely tokens whose probabilities add up to the threshold. A lower top-p narrows the choices
- Content filters can flag or block harmful prompts or responses, depending on the policy. They do not verify factual accuracy
- Monitor latency, errors, and token usage. Use logs to investigate failures without exposing sensitive prompts or responses

