# Bedrock CrewAI Cloud Project

A simple CrewAI project that integrates with AWS Bedrock agents for cloud deployment.

**Repository**: [https://github.com/bnikheel-grid/crew-ai](https://github.com/bnikheel-grid/crew-ai)

## Project Structure

```
bedrock-crewai-cloud/
├── agents/
│   ├── analyst_agent.py      # Data analyst agent
│   └── coordinator_agent.py  # Project coordinator agent
├── tasks/
│   └── analysis_tasks.py     # Analysis tasks
├── tools/
│   └── bedrock_agent_tool.py # Bedrock integration tool
├── app.py                    # Flask HTTP endpoint
├── crew.py                   # Main crew orchestration
├── main.py                   # Entry point
└── README.md                 # This file
```

## Features

- **Bedrock Integration**: Uses AWS Bedrock agents for code execution and calculations
- **Simple Agents**: Two agents - Analyst and Coordinator
- **Basic Tasks**: Calculation, data analysis, and timestamp generation
- **Cloud Ready**: Flask endpoints ready for serverless deployment

## Quick Start

1. **Activate the virtual environment**:
   ```bash
   source ../venv_latest/bin/activate
   ```

2. **Set up environment variables**:
   ```bash
   cp config.env.example .env
   # Edit .env with your AWS credentials
   ```

3. **Run the demo**:
   ```bash
   python main.py
   ```

## Configuration

### Environment Variables

The project uses environment variables for AWS credentials. Set up your environment:

1. **Copy the example configuration**:
   ```bash
   cp config.env.example .env
   ```

2. **Fill in your AWS credentials** in the `.env` file:
   ```bash
   AWS_ACCESS_KEY_ID=your_aws_access_key_id_here
   AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key_here
   AWS_SESSION_TOKEN=your_aws_session_token_here
   AWS_DEFAULT_REGION=us-east-1
   ```

3. **Load environment variables**:
   ```bash
   source .env
   ```

### Default Configuration
- Agent ARN: `arn:aws:bedrock-agentcore:us-east-1:928734899669:runtime/auto_permissions_agent-K292735whQ`
- Region: `us-east-1`

## Cloud Deployment

This project is ready for deployment to CrewAI Cloud platforms:

- **Flask HTTP Endpoints**: `/run`, `/health`, `/`
- **Environment Variables**: AWS credentials via environment
- **Requirements**: All dependencies specified in `requirements.txt`

## Example Output

The demo will run three tasks:
1. **Calculation Task**: 25 * 4 = 100
2. **Data Analysis Task**: Sum of [10, 20, 30] = 60
3. **Timestamp Task**: Current date and time

Each task uses the Bedrock agent to execute Python code and return results.
