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

