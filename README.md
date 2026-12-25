# LLM from scratch

A GPT-style language model built step by step in PyTorch, one notebook per chapter.

---

<img src="figures/initial/heirarchial-relationship.png" alt="Heirarchial Relationship" width="600">

> As this hierarchical depiction of the relationship between the different fields suggests, LLMs represent a specific application of deep learning techniques, using their ability to process and generate humanlike text. Deep learning is a specialized branch of machine learning that focuses on using multilayer neural networks. Machine learning and deep learning are fields aimed at implementing algorithms that enable computers to learn from data and perform tasks that typically require human intelligence.

---

<img src="figures/initial/training.png" alt="Training" width="600">

> Pretraining an LLM involves next-word prediction on large text datasets. A pretrained LLM can then be fine-tuned using a smaller labeled dataset.

---

<img src="figures/initial/transformer-architecture.png" alt="Transformer Architecture" width="600">

> A simplified depiction of the original transformer architecture, which is a deep learning model for language translation. The transformer consists of two parts: (a) an encoder that processes the input text and produces an embedding representation (a numerical representation that captures many different factors in different dimensions) of the text that the (b) decoder can use to generate the translated text one word at a time. This figure shows the final stage of the translation process where the decoder has to generate only the final word (“Beispiel”), given the original input text (“This is an example”) and a partially translated sentence (“Das ist ein”), to complete the translation.

---

<img src="figures/initial/bert-gpt.png" alt="Transformer like Bert and GPT" width="600">

> A visual representation of the transformer’s encoder and decoder submodules. On the left, the encoder segment exemplifies BERT-like LLMs, which focus on masked word prediction and are primarily used for tasks like text classification. On the right, the decoder segment showcases GPT-like LLMs, designed for generative tasks and producing coherent text sequences.

---

<img src="figures/initial/gpt-architecture.png" alt="GPT Architecture" width="600">

>  The GPT architecture employs only the decoder portion of the original transformer. It is designed for unidirectional, left-to-right processing, making it well suited for text generation and next-word prediction tasks to generate text in an iterative fashion, one word at a time.

---

<img src="figures/initial/stages-of-coding-llm.png" alt="Stages of Coding an LLM" width="600">

> The three main stages of coding an LLM are implementing the LLM architecture and data preparation process (stage 1), pretraining an LLM to create a foundation model (stage 2), and fine-tuning the foundation model to become a personal assistant or text classifier (stage 3)

## Setup

```bash
uv sync
uv run jupyter lab embeddings.ipynb
```
