# macOS / Apple Silicon Setup Guide

This guide provides step-by-step instructions for setting up the Jenkins AI Chatbot plugin locally on macOS with Apple Silicon (M1/M2/M3).

## Prerequisites

- macOS with Apple Silicon (M1, M2, or M3)
- Python 3.12 or 3.13 (the pinned dependencies do not support 3.14 yet)
- Node.js 24.11+
- Java JDK 17+ and Maven 3.9.6+
- Homebrew

## Installation Steps

### 1. Install System Dependencies

```bash
brew install cmake python@3.12
xcode-select --install
```

### 2. Clone the Repository

```bash
git clone https://github.com/jenkinsci/resources-ai-chatbot-plugin
cd resources-ai-chatbot-plugin
```

### 3. Setup the Backend

```bash
cd chatbot-core
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements-cpu.txt
pip install llama-cpp-python
```

> **Note:** `llama-cpp-python` is required but not listed in `requirements-cpu.txt`. It must be installed manually before running the API.

### 4. Download the LLM Model (~4GB)

```bash
mkdir -p api/models/mistral
curl -L -o api/models/mistral/mistral-7b-instruct-v0.2.Q4_K_M.gguf \
  https://huggingface.co/TheBloke/Mistral-7B-Instruct-v0.2-GGUF/resolve/main/mistral-7b-instruct-v0.2.Q4_K_M.gguf
```

### 5. Enable Apple Metal GPU Acceleration

Open `chatbot-core/api/config/config.yml` and change:

```diff
- gpu_layers: 0
+ gpu_layers: 32
```

> **Important:** The default `gpu_layers: 0` causes all inference to run on CPU, resulting in response times of 5+ minutes. Setting it to 32 enables Apple Metal GPU acceleration, reducing response time to under 30 seconds.

### 6. Run the Data Pipeline

From the repo root:

```bash
cd ..
make run-data-pipeline
```

Monitor progress:

```bash
tail -f logs/data-pipeline.log
```

> **Note:** This may take a while. This only needs to be run once. Embeddings are persisted to disk.

### 7. Start the Backend

From the repo root:

```bash
make api
```

API available at `http://127.0.0.1:8000`

### 8. Run the Frontend or Jenkins Plugin

For frontend-only development, run the Vite development server in a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend available at `http://localhost:5173`.

To test the bundled frontend in Jenkins, keep the backend running and start the plugin from the repository root in a second terminal:

```bash
mvn hpi:run
```

## Verifying Your Setup

When using the Vite development server, open `http://localhost:5173`. When using the bundled plugin, open the Jenkins URL shown by Maven and send a test message from the chatbot panel.
You should see a response within 30 seconds with GPU acceleration enabled.

You can also verify the API directly:

```bash
curl -X POST http://127.0.0.1:8000/api/chatbot/sessions \
  -H "Content-Type: application/json"
```

## Common Issues

### LLM not loading

- Ensure `llama-cpp-python` is installed in the venv
- Verify the model file exists at `chatbot-core/api/models/mistral/mistral-7b-instruct-v0.2.Q4_K_M.gguf`
- Check that `gpu_layers: 32` is set in `config.yml`

### Slow responses (5+ minutes)

- This indicates CPU-only inference
- Ensure `gpu_layers: 32` is set in `config.yml`
- Verify Metal GPU support: `system_profiler SPDisplaysDataType | grep Metal`

### Backend already set up message

- If you see "Backend already set up. Skipping...", the venv already exists
- To reinstall dependencies: run `make clean`, then repeat [step 3](#3-setup-the-backend). `make clean` also removes `llama-cpp-python`
