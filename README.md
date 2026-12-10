# RL English Agents

An experiment in evolving a population of agents that start out writing gibberish and are selected, mutated and scored toward English, with a live dashboard to watch it happen.

[Demo video](https://www.youtube.com/watch?v=xQRSR4TadaM)

![The dashboard at generation 0, with each agent's output and score](docs/screenshot.png)

## What it does

- Runs a population of text-producing agents and scores what each one writes.
- Keeps the best, then creates the next generation through mutation, crossover and imitation.
- Supports several agent types: character-level and word-level neural agents, and word-genome agents.
- Streams every generation to the browser: each agent's text, its score, the score history and the best outputs so far.
- Lets you start, stop, reset and reconfigure the run from the dashboard.

## How it works

I split it into a FastAPI backend that runs the simulation and a React dashboard that watches it over a WebSocket. Each generation, agents produce text and a scorer grades it with local rules plus two small pretrained models (`distilgpt2` for how natural the text reads, `all-MiniLM-L6-v2` for relevance). Evolution then picks the winners and builds the next population. A shared memory records patterns that scored well so later agents can reuse them.

## Stack

Python, FastAPI, WebSockets, PyTorch, Transformers, Sentence Transformers, React, TypeScript, Vite.

## Run it locally

```bash
git clone https://github.com/anishkganesh/rl-english-agents.git
cd rl-english-agents/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

In a second terminal:

```bash
cd rl-english-agents/frontend
npm ci
npm run dev
```

Open http://localhost:3000. The first run downloads the scoring models.

## Notes

- The agents don't learn English from nothing: the word lists and pretrained scoring models give them prior knowledge of the language.
- GPT-assisted scoring and chat are optional and need an OpenAI key.

## License

[MIT](LICENSE)
