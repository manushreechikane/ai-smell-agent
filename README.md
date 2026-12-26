# 👃 AI Smell Agent (Computational Olfaction)

An AI agent that predicts how chemical molecules smell from their molecular structure and reasons about fragrance blends using tool-calling.

## How It Works
1. **Dataset (`01_explore_data.ipynb`)**: Uses the 4,983-molecule curated GoodScents + Leffingwell odor dataset (138 odor descriptors, inspired by Google Research's Principal Odor Map / OpenPOM).
2. **ML Smell Brain (`02_train_smell_model.ipynb`)**: Converts SMILES molecular strings into 1,024-bit Morgan fingerprints using **RDKit** and trains a multi-label Neural Network (`MLPClassifier`) to predict odor probabilities.
3. **AI Agent (`03_smell_agent.ipynb`)**: Connects the trained model + PubChem API to **Gemini** via function calling so users can ask natural-language questions about scents and blends.
4. **Web UI (`04_web_app.ipynb`)**: Interactive Gradio chat interface.

## Tech Stack
- Python, scikit-learn, RDKit, Pandas, NumPy
- Google GenAI SDK (`gemini-2.5-flash` with custom tools)
- PubChem REST API & Gradio
