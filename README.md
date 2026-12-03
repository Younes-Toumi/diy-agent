# diy-agent
A pure local implementation from scratch of an AI-agent using python and ollama.

**Live implementation available on my YouTube-Channel:**
- **Part 1** Ollama + Python basics: https://youtu.be/nn2BSO19iOk
- **Part 2** Tool-calling and agenting-loop: https://youtu.be/D-xk3d0v7bk

# Features
- continues discussion
- history: save/load into context
- tool calling:
    - simulation of a projectile
    - study influence of changing a parameter and save result to figues
    - multiply two numbers and saves result to file
- agenting loop
- currents commands:
    - `/bye` to save and exit
    - `/clear` to clear history

# Examples
1. User asks a question (`user: ...`)
2. Assistant looks for matching tools (`name: ...`)
3. Request to call tools with arguemnts (`arguments: ...`)
4. Tool return result: (`result: ...`)
5. Assistant formulate response back + explains: (`assistant: ...`)
<p align="center">
    <img src="assets/diy_agent_asset.png" 
    alt="usage example of diy-agent"
  />
</p>


The agent at the end generated following figures:

<p align="center">
    <img src="assets/parameter_study_drag_coefficient.png" 
    alt="influence of drag coefficient"
    width=70%
  />
</p>


# Project Structure
```text
diy-agent
├── histories/               
├── results/                 
├── figures/                 
└── src/
    ├── agent_tools.py       # tools agent call upon
    ├── agent_utils.py       # how to save/load history
    ├── main.py              # main agent loop
    └── projectile.ipynb     # notebook that explains the projectile sim
```

# Requirements
- python 3.10+
- ollama installed and running + an installed ollama local model (ex. `MODEL = "qwen3:8b"`)

```bash
ollama pull qwen3:8b
```

# Installation
clone the repo, create a `.venv`, install dependencies and run the `main.py` file:

```bash
git clone https://github.com/Younes-Toumi/diy-agent.git
cd diy-agent
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/main.py
```

If the model name differs on your machine, check `ollama list` and update `MODEL` at the top of `src/main.py`.
