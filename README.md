**This note is not well structured!**

### Contents:
- 1. Understand LLMs(i didnt note this)
- 2. [Working with text data](c2-working-with-text-data)
    - 2.1. Understanding word embeddings
    - 2.2. [Tokenizing text](c2-working-with-text-data/tokenizing-text.ipynb)
    - 2.3. [Converting tokens into token IDs](c2-working-with-text-data/tokens-to-ids.ipynb)
    - 2.4. [Adding special context tokens](c2-working-with-text-data/adding-special-context-tokens.ipynb)
    - 2.5. [Byte pair encoding](c2-working-with-text-data/byte-pair-encoding.ipynb)
    - 2.6. [Data sampling with a sliding window](c2-working-with-text-data/data-sampling.ipynb)
    - 2.7. [Creating token embeddings](c2-working-with-text-data/create-token-embedding.ipynb)
    - 2.8. [Encoding word positions](c2-working-with-text-data/encoding-word-positions.ipynb)
- 3. Coding Attention Mechanisms
    - 3.1. The problem with modeling long sequences
    - 3.2. Capturing data dependencies with attention mechanisms
    - 3.3. [Attending to different parts of the input with self-attention](c3-attention/self-attention-without-trainable-weights.ipynb)
    - 3.4. [Implementing self-attention with trainable weights](c3-attention/self-attention-with-trainable-weights.ipynb)
    - 3.5. [Hiding future words with causal attention](c3-attention/causal-attention.ipynb)
    - 3.6. [Extending single-head attention to multi-head attention](c3-attention/multi-head-attention.ipynb)
- 4. [Implementing a GPT model from Scratch To Generate Text(all-in-one chapter note)](c4-implement-gpt/llm-architecture.ipynb)
    - 4.1. Coding an LLM architecture
    - 4.2. Normalizing activations with layer normalization
    - 4.3. Implementing a feed forward network with GELU activations
    - 4.4. Adding shortcut connections
    - 4.5. Connecting attention and linear layers in a transformer block
    - 4.6. Coding the GPT model
    - 4.7. Generating text
- 5. [Pretraining on Unlabeled Data(make sure you have atleast 8GB VRAM, or use google colab)](c5-pretraining/c5-notebook.ipynb)
    - 5.1. Evaluating generative text models
    - 5.2. Training an LLM
    - 5.3. Decoding strategies to control randomness
    - 5.4. Loading and saving model weights in PyTorch
    - 5.5. Loading pretrained weights from OpenAI

### Usage
- Clone this repo:
```bash
git clone https://github.com/quangliz/build-a-llm.git
```
- Set up env, i use `uv` instead of `pip`
```bash
# if u have not installed it yet
pip install uv

# install dependencies
uv sync
```
