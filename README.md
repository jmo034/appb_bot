# Appendix B Rate Query Bot

An AI-powered conversational bot for Microsoft Teams that enables users to query logistics rates, free time policies, and carrier/shipper comments from Appendix B Excel files stored in SharePoint.

## Overview

This bot provides a natural language interface for Ford Global Program team members to quickly access rate information without manually navigating Excel files or SharePoint folders.

### Key Features

- **Version Management**: Query specific Appendix B versions or use the latest
- **Rate Queries**: Retrieve ocean, air, and rail rates by origin/destination/equipment
- **Free Time Lookup**: Access free time policies by lane and carrier
- **Comments Extraction**: Semantic search through carrier and shipper comments
- **Data Validation**: Never hallucinates—returns only verified data from source files
- **Natural Language**: Conversational interface with context memory

## Architecture

### Hybrid Retrieval System

- **Structured Parsing**: Direct column/row lookups using pandas for numeric rate values
- **Semantic RAG**: Vector-based search for comments, free time policies, and textual fields
- **SharePoint Integration**: Connects to Teams/SharePoint via Microsoft Graph API

## Technology Stack

- **Platform**: Microsoft Teams (Azure Bot Service or Copilot Studio)
- **Language**: Python 3.9+
- **Data Processing**: pandas, openpyxl
- **AI/ML**: Azure OpenAI, embeddings, vector search
- **Authentication**: Azure AD OAuth 2.0
- **Storage**: Azure Storage / Vector DB

## Project Structure

```
appb_bot/
  |- src/
  |    |- agent_prompt.md          # System prompt definition
  |    |- rag/                     # Semantic retrieval modules
  |    |- parsers/                 # File parsing utilities
  |    |- sharepoint/              # SharePoint integration
  |    |- utils/                   # Helper functions
  |
  |- models/                       # ML model configs/checkpoints
  |- tests/                        # Unit and integration tests
  |- config.json                   # Environment configurations
  |- requirements.txt              # Python dependencies
  |- .gitignore
  |- README.md
```

## Getting Started

### Prerequisites

- Python 3.9 or higher
- Azure subscription with Bot Service / Copilot Studio
- Microsoft Graph API access
- SharePoint permissions for Appendix B folder

### Installation

```bash
# Clone the repository
git clone https://github.com/[your-org]/appb_bot.git
cd appb_bot

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your Azure credentials and SharePoint paths
```

### Configuration

Create a `config.json` file with:

```json
{
  "sharepoint_site": "/teams/FordGlobalProgram",
  "appendix_b_path": "/Shared Documents/Global/Appendix B/2025-2026/latest/",
  "azure_openai_endpoint": "your-endpoint",
  "bot_id": "your-bot-id"
}
```

## Usage

### Example Queries

- "What is the ocean rate from Shanghai to Los Angeles in version 39?"
- "Show me carrier comments for the Frankfurt to Detroit lane"
- "What's the free time for air shipments from Tokyo to Chicago?"
- "Does a rate exist for Beijing to New York via rail?"
- "Switch to version 40"

## Development

### Running Tests

```bash
pytest tests/
```

### Deployment

Deployments are managed via GitHub Actions:

- **main branch**: Production environment
- **dev branch**: Testing/staging environment

## Documentation

- [Product Requirements Document (PRD)](PRD_SharePoint_Rate_Query_Bot.md)
- [AI Agent Specification](ai_agent_specification.md)

## Contributing

1. Create a feature branch from `dev`
2. Make your changes with tests
3. Submit a pull request to `dev` branch
4. Admin reviews and approves before merging to `main`

## Security

- All data access requires Azure AD authentication
- No query content is persisted
- Encryption in transit (TLS 1.2+) and at rest
- Audit logging enabled

## Support

For issues or questions, contact the Ford Global Program team or create an issue in this repository.

## License

[Specify your license here]

---

**Version**: 1.0  
**Last Updated**: January 2026  
**Maintainer**: Ford Global Program Team
