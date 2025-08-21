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

## After using the application, you should be able to view traces in your SigNoz Cloud platform:

### Traces

<img width="1112" height="104" alt="langchain-trace" src="https://github.com/user-attachments/assets/953817ad-7940-4a60-9286-c39937d9e67e" />
<img width="1443" height="760" alt="langchain-detailed-trace" src="https://github.com/user-attachments/assets/2ad1cc2c-67de-4f74-8558-8d2587158b55" />
