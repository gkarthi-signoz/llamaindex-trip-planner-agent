# LangChain-Trip-Planner-Agent-Demo

Using OpenInference and OpenTelemetry to send traces from your LangChain agent app to Signoz

## Getting Started
First, install all the necessary dependencies for the backend:

*Optional*
Create Python virtual env:
```bash
python -m venv myenv && \
source myenv/bin/activate
```
Then:
```bash
pip install -r requirements.txt
```

Install all the necessary dependencies for the frontend:
```bash
cd frontend && \
npm install
```

Next create a .env file with the following(in root directory):
```bash
OPENAI_API_KEY=<your-openai-api-key>
SIGNOZ_INGESTION_KEY=<your-signoz-ingestion-key>
```

Run the demo apis backend:
```bash
uvicorn apis:app --reload
```

Run the fastapi backend:
```bash
uvicorn main:app --reload --port 8001
```

Run the frontend:
```bash
cd frontend && \
npm start
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result and interact with the application.
