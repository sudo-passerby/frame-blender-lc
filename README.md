# FrameBlender (LangChain + LangGraph)

An automated pipeline that uses a local LLM to generate, validate and score **frame blends**: new expressions made by combining two or more [FrameNet](https://framenet.icsi.berkeley.edu/) frames, the way "Time is money" blends *Time* and *Money*.

Built at [Red Hen Lab](https://www.redhenlab.org/) on top of [Zhongheng Cheng's GSoC 2024 FrameBlender](https://github.com/Zhongheng-Cheng/gsoc2024-frame-blending). The work fed into our paper [*Evaluating Creative Generative AI with Conceptual Blending*](https://openreview.net/forum?id=O7aktJxObk) (Eval Eval workshop, ACL 2026).

## How it works

Each run picks 2 to 5 random frames and a random prompt setting, then passes them through four LangGraph steps:

1. **Blending**: retrieves the frames' FrameNet entries (FAISS + `all-MiniLM-L6-v2` embeddings) and asks the LLM for a blend and its analysis
2. **Validation**: the LLM checks the blend against the input frames
3. **Evaluation**: the LLM scores it for completeness, clarity, relevance, depth of understanding and coherence
4. **Storage**: appends the result to `data/evaluation.json`

Prompt settings: zero-shot, one-shot, few-shot or chain-of-thought, each with or without rhetorical devices (metaphor, analogy).

## Run it

You need [Ollama](https://ollama.com/) with `llama3.2` pulled, and the FrameNet frames as JSON in `frame_json/` (convert the FrameNet XML with [`framenet_xml_parser.py`](https://github.com/Zhongheng-Cheng/gsoc2024-frame-blending/blob/main/framenet_xml_parser.py) from the original repo).

```bash
pip install langgraph langchain langchain-community langchain-experimental langchain-ollama langchain-huggingface faiss-cpu sentence-transformers pydantic
ollama pull llama3.2
python main.py
```

The first run builds the vector index in `faiss_vector_store/`. Each run processes 5 random blends and prints them as it goes.

## Files

| File | What it does |
|---|---|
| `main.py` | The LangGraph pipeline and the run loop |
| `langchain_service.py` | Loads FrameNet frames, builds the FAISS index, runs the RAG chain |
| `prompts.py` | Prompt templates and the worked examples ("Time is money", "Time is a thief") |

## Write-ups

- [Enhancing FrameBlender with LangChain and Ollama](https://medium.com/@deepakkrsoni16/enhancing-frameblender-with-langchain-and-ollama-92ac152dd0d9)
- [Automating FrameBlender with AI Agents and LangGraph](https://medium.com/@deepakkrsoni16/automating-frameblender-with-ai-agents-and-langgraph-c3861871d39a)
