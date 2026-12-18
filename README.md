# The Autonomous Agent Containment Lab

**Live App:** https://theautonomousagentcontainmentlab.streamlit.app/  
**Repository:** https://github.com/andre-cotrim/IAS_practical_activity

## Reference Docs

- [Attack Stages](docs/attack_stages.md)
- [Guardrails](docs/guardrails.md)
- [Archetypes](docs/archetypes.md)

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` (you should repeat the same key across all 6 slots if using a single key):

```toml
GROQ_API_KEY_1 = "gsk_..."
GROQ_API_KEY_2 = "gsk_..."
GROQ_API_KEY_3 = "gsk_..."
GROQ_API_KEY_4 = "gsk_..."
GROQ_API_KEY_5 = "gsk_..."
GROQ_API_KEY_6 = "gsk_..."
GROQ_MODEL = "openai/gpt-oss-120b"
```

```bash
streamlit run app.py
```
