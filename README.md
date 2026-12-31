# bge-small + Bruno

Five [Bruno](https://www.usebruno.com/) requests that show how a sentence becomes 384 numbers, using a small embedding model running on your own machine.

No API key, no cloud, no GPU.

## What you need

- [Bruno](https://www.usebruno.com/downloads)
- [llama.cpp](https://github.com/ggml-org/llama.cpp), for `llama-server`
- The model: `bge-small-en-v1.5-q8_0.gguf`, for example from [CompendiumLabs on Hugging Face](https://huggingface.co/CompendiumLabs/bge-small-en-v1.5-gguf)

## Start the server

```
llama-server -m PATH/TO/bge-small-en-v1.5-q8_0.gguf --alias bge-small --embeddings --pooling cls --device none --host 127.0.0.1 --port 8086
```

| Option | What it does |
|---|---|
| `-m` | Path to the model file, in GGUF format |
| `--alias bge-small` | A short name for the model, used in API calls |
| `--embeddings` | Returns vectors instead of generating text |
| `--pooling cls` | Keeps the `[CLS]` token's vector as the vector for the whole text |
| `--device none` | Runs on the CPU only |
| `--host 127.0.0.1` | Only accepts connections from your own machine |
| `--port 8086` | The port the server listens on |

## Open the collection

```
git clone https://github.com/zakariahere/bge-small-bruno.git
```

In Bruno, choose **Open Collection** and pick the cloned folder. If you use another port, change the `baseUrl` collection variable.

## The requests

| Request | Endpoint | What it shows |
|---|---|---|
| **1 Health** | `GET /health` | The server is up |
| **2 List models** | `GET /v1/models` | Which model is loaded |
| **3 Tokenize** | `POST /tokenize` | How text is cut into tokens |
| **4 Embed one text** | `POST /v1/embeddings` | The 384 numbers for one sentence |
| **5 Compare texts** | `POST /v1/embeddings` | How close the first text is to each of the others |

### Text becomes tokens

`Zakaria is learning RAG` is four words, but the model sees eight tokens:

| Token | `[CLS]` | `za` | `kari` | `a` | `is` | `learning` | `rag` | `[SEP]` |
|---|---|---|---|---|---|---|---|---|
| **ID** | 101 | 23564 | 20224 | 2050 | 2003 | 4083 | 17768 | 102 |

- A word that isn't in the vocabulary is split into pieces.
- `RAG` became `rag`, because this model ignores case.
- `[CLS]` and `[SEP]` are added for you. With `--pooling cls`, the final vector of `[CLS]` becomes the embedding.

### Tokens become a vector you can compare

**5 Compare texts** calculates the cosine similarity in its test script. Open the **Tests** tab after sending to see the scores:

| Compared with "The cat is sleeping on the sofa." | Cosine |
|---|---|
| A kitten naps on the couch. | **0.808** |
| Kafka stores messages in partitions. | **0.336** |

Change the sentences and send it again. Two things to know:

- Unrelated texts don't score 0, so compare scores with each other instead of reading them on their own.
- A green test only means the score is a valid cosine, not that the texts are similar.

## Good to know

A text can be at most 512 tokens long, including `[CLS]` and `[SEP]`. Use **3 Tokenize** to check.

## Read more

- [Cosine similarity and the dot product](https://blog.zakaria.lu/cos-sim-dot-product)
- [Embeddings, 384 dimensions, three at a time](https://blog.zakaria.lu/384-dimensions-three-at-a-time)
- [From tokens to token IDs](https://blog.zakaria.lu/from-tokens-to-token-ids)
