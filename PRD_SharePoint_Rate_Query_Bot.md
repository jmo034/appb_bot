# Product Requirements Document (PRD)
## SharePoint-Based Rate Query Bot for Microsoft Teams

**Version:** 1.0  
**Date:** January 19, 2026  
**Product Owner:** [To be assigned]  
**Target Release:** Q1 2026  

---

## 1. Executive Summary

### 1.1 Product Vision
An AI-powered conversational bot deployed in Microsoft Teams that enables Ford Global Program team members to quickly query logistics rates, free time policies, and carrier/shipper comments from Appendix B Excel files stored in SharePoint—without manual file navigation or Excel expertise.

### 1.2 Problem Statement
Currently, users must:
- Manually navigate SharePoint/Teams folders to find the correct Appendix B version
- Open large Excel files and search through multiple sheets
- Understand complex rate structures and column mappings
- Spend significant time finding answers to simple rate queries

This results in lost productivity, potential errors, and delayed decision-making.

### 1.3 Solution Overview
A Microsoft Teams bot that:
- Provides natural language interface for rate queries
- Automatically retrieves data from SharePoint-stored Excel files
- Uses hybrid AI approach (structured parsing + semantic RAG) for accurate answers
- Validates data existence and never hallucinates values
- Supports version selection and multi-document reference

---

## 2. Goals and Objectives

### 2.1 Business Goals
- **Efficiency:** Reduce average query time from 5-10 minutes to under 30 seconds
- **Accessibility:** Enable non-technical users to access rate data conversationally
- **Accuracy:** Eliminate manual lookup errors through automated retrieval
- **Scalability:** Support entire Ford Global Program team without training overhead

### 2.2 Success Metrics
| Metric | Target | Measurement Period |
|--------|--------|-------------------|
| User Adoption Rate | 80% of team members | 3 months post-launch |
| Query Success Rate | >95% | Monthly |
| Average Response Time | <5 seconds | Per query |
| User Satisfaction | >4.5/5 | Quarterly survey |
| Reduction in Manual Lookups | >70% | 6 months post-launch |

### 2.3 Non-Goals (Out of Scope)
- Editing or updating rate files (read-only access)
- Rate negotiation or approval workflows
- Integration with external pricing systems
- Mobile app development (Teams mobile client support only)
- Historical trend analysis or predictive analytics

---

## 3. User Personas and Stakeholders

### 3.1 Primary Users
**Persona: Logistics Coordinator (Sarah)**
- **Role:** Manages daily shipment planning
- **Needs:** Quick access to current rates for route planning
- **Pain Points:** Time lost navigating Excel files, uncertainty about which version is current
- **Usage Pattern:** 10-15 queries per day

**Persona: Operations Manager (Michael)**
- **Role:** Oversees regional logistics operations
- **Needs:** Rate validation, carrier comment review, exception handling
- **Pain Points:** Difficult to extract context from comments, needs quick validation
- **Usage Pattern:** 5-8 queries per day, often during meetings

**Persona: New Team Member (Jessica)**
- **Role:** Recently onboarded analyst
- **Needs:** Easy way to learn rate structure without extensive training
- **Pain Points:** Overwhelmed by complex Excel files, unclear data relationships
- **Usage Pattern:** Learning-focused queries, 20+ per week initially

### 3.2 Stakeholders
- **Admin Team:** Responsible for bot monitoring, error resolution, and content updates
- **IT/Security:** Ensure compliance with data access policies
- **Ford Global Program Leadership:** Sponsor and budget owner
- **End Users:** All Ford Teams channel members

---

## 4. Functional Requirements

### 4.1 Version Management
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-1.1 | Bot shall ask user which Appendix B version to query | P0 | User prompted on first query in session |
| FR-1.2 | Bot shall remember version selection for session duration | P0 | No re-prompting unless user switches versions |
| FR-1.3 | Bot shall support explicit version switching command | P1 | User can type "switch to version 40" |
| FR-1.4 | Bot shall default to latest version if user requests | P1 | "Use latest version" command works |
| FR-1.5 | Bot shall validate version exists before querying | P0 | Error message if version not found |

### 4.2 Rate Query Capabilities
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-2.1 | Bot shall retrieve ocean rates by origin/destination/equipment | P0 | Exact numeric values returned |
| FR-2.2 | Bot shall retrieve air rates by origin/destination/weight bracket | P0 | Accurate rate matching |
| FR-2.3 | Bot shall identify when multiple rates match criteria | P1 | Disambiguation prompt presented |
| FR-2.4 | Bot shall confirm when no matching rate exists | P0 | Clear "not found" message |
| FR-2.5 | Bot shall support partial location matching | P2 | "Shanghai" matches "Shanghai, China" |

### 4.3 Free Time Queries
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-3.1 | Bot shall retrieve free time policies by lane/carrier | P0 | Correct values from Excel or linked docs |
| FR-3.2 | Bot shall parse free time from supporting documents if needed | P1 | Semantic extraction from PDFs/Word docs |
| FR-3.3 | Bot shall differentiate origin vs destination free time | P1 | Clarifies which location applies |

### 4.4 Comment and Context Retrieval
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-4.1 | Bot shall extract carrier comments using semantic search | P0 | Relevant text returned from comments column |
| FR-4.2 | Bot shall extract shipper comments using semantic search | P0 | Relevant text returned from comments column |
| FR-4.3 | Bot shall handle empty/null comment fields gracefully | P1 | "No comments available" response |
| FR-4.4 | Bot shall support follow-up context questions | P2 | "Tell me more" command works |

### 4.5 Data Validation
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-5.1 | Bot shall never hallucinate or infer values | P0 | Only source data returned |
| FR-5.2 | Bot shall validate lane existence before querying rates | P0 | Clear existence confirmation |
| FR-5.3 | Bot shall distinguish between "rate = 0" and "no rate" | P1 | Explicit messaging for each case |
| FR-5.4 | Bot shall cite Excel row/column when providing values | P2 | Source reference included |

### 4.6 Error Handling and Clarification
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-6.1 | Bot shall ask clarifying questions when query is ambiguous | P0 | User prompted for missing info |
| FR-6.2 | Bot shall provide helpful error messages | P0 | No technical jargon in user-facing errors |
| FR-6.3 | Bot shall notify admin when SharePoint connection fails | P0 | Alert sent to admin channel |
| FR-6.4 | Bot shall gracefully handle file parsing errors | P1 | Fallback message displayed |

### 4.7 Supporting Document Access
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| FR-7.1 | Bot shall load supporting PDFs/Word docs when referenced | P1 | Semantic search across doc types |
| FR-7.2 | Bot shall identify relevant supporting docs automatically | P2 | Context-aware doc suggestions |

---

## 5. Technical Requirements

### 5.1 Architecture
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| TR-1.1 | Hybrid retrieval system (structured + RAG) | P0 | Pandas for structured data, vector DB for semantic |
| TR-1.2 | SharePoint integration via Microsoft Graph API | P0 | OAuth 2.0 authentication |
| TR-1.3 | Deploy on Azure Bot Service or Copilot Studio | P0 | Scalable, Microsoft-native platform |
| TR-1.4 | Version control via GitHub (main/dev branches) | P0 | CI/CD pipeline for deployments |

### 5.2 SharePoint Integration
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| TR-2.1 | Read access to `/teams/FordGlobalProgram/Shared Documents/Global/Appendix B/` | P0 | Service account or delegated access |
| TR-2.2 | Support for .xlsx, .pdf, .docx file formats | P0 | Multiple parsers implemented |
| TR-2.3 | Cache file metadata to reduce API calls | P1 | Hourly refresh recommended |
| TR-2.4 | Handle file versioning and folder structure changes | P1 | Dynamic path resolution |

### 5.3 Data Processing
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| TR-3.1 | Python-based Excel parsing (pandas/openpyxl) | P0 | Column mapping configuration |
| TR-3.2 | RAG system for semantic queries (embeddings + vector search) | P0 | Azure OpenAI or equivalent |
| TR-3.3 | Structured query engine for rate lookups | P0 | SQL-like filtering on DataFrame |
| TR-3.4 | Maximum query response time: 5 seconds | P0 | Performance optimization required |

### 5.4 Security and Compliance
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| TR-4.1 | SSO authentication via Azure AD | P0 | Teams identity passthrough |
| TR-4.2 | Role-based access control (Ford Teams members only) | P0 | Channel-level permissions |
| TR-4.3 | No data persistence of query content | P1 | Privacy-preserving design |
| TR-4.4 | Audit logging of all queries and responses | P1 | Compliance tracking |
| TR-4.5 | Encryption in transit and at rest | P0 | TLS 1.2+, Azure encryption standards |

### 5.5 Repository Structure
```
appb_bot/
  |- src/
  |    |- agent_prompt.md          # System prompt definition
  |    |- rag/                     # Semantic retrieval modules
  |    |    |- embeddings.py
  |    |    |- vector_store.py
  |    |- parsers/                 # File parsing utilities
  |    |    |- excel_parser.py
  |    |    |- pdf_parser.py
  |    |- sharepoint/              # SharePoint integration
  |    |    |- connector.py
  |    |    |- auth.py
  |    |- utils/                   # Helper functions
  |         |- validators.py
  |         |- error_handlers.py
  |
  |- models/                       # ML model configs/checkpoints
  |- tests/                        # Unit and integration tests
  |    |- test_parsers.py
  |    |- test_rag.py
  |    |- test_sharepoint.py
  |
  |- config.json                   # Environment configurations
  |- requirements.txt              # Python dependencies
  |- README.md                     # Setup and deployment guide
  |- PRD_SharePoint_Rate_Query_Bot.md  # This document
```

---

## 6. User Experience Requirements

### 6.1 Conversational Interface
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| UX-1.1 | Natural language query support | P0 | "What's the rate from Shanghai to LA?" |
| UX-1.2 | Conversational memory within session | P0 | Follow-up questions reference prior context |
| UX-1.3 | Friendly, professional tone | P0 | Avoid robotic responses |
| UX-1.4 | Structured response formatting | P1 | Use tables/cards for multi-value results |

### 6.2 Onboarding and Help
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| UX-2.1 | Welcome message on first interaction | P0 | Explains bot capabilities |
| UX-2.2 | `/help` command with example queries | P0 | At least 5 example queries shown |
| UX-2.3 | Inline suggestions for incomplete queries | P2 | "Did you mean...?" prompts |

### 6.3 Response Quality
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| UX-3.1 | Clear indication when data is missing | P0 | "No rate found for this lane in version 39" |
| UX-3.2 | Source attribution for all answers | P1 | "Found in Appendix B v39, Row 47" |
| UX-3.3 | Concise answers (under 200 words for simple queries) | P1 | User testing for verbosity |

---

## 7. Admin and Reinforcement Workflow

### 7.1 Admin Capabilities
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| AD-1.1 | Admin dashboard for query monitoring | P1 | View query volume, errors, response times |
| AD-1.2 | Error notification system | P0 | Alerts for SharePoint failures, parsing errors |
| AD-1.3 | Manual override for bot responses | P2 | Admin can correct answers in real-time |

### 7.2 Continuous Improvement
| ID | Requirement | Priority | Details |
|----|-------------|----------|---------|
| AD-2.1 | Collect user feedback on responses (thumbs up/down) | P1 | Feedback stored for review |
| AD-2.2 | Admin reviews flagged responses weekly | P1 | Improvement backlog maintained |
| AD-2.3 | Update GitHub repo with approved changes | P0 | Main branch = production, dev = testing |
| AD-2.4 | Automated deployment from main branch | P1 | CI/CD pipeline triggers on merge |

---

## 8. Dependencies and Integration Points

### 8.1 Internal Dependencies
- **Microsoft Teams:** Primary deployment platform
- **SharePoint Online:** Data source for all rate files
- **Azure Active Directory:** Authentication and authorization
- **Azure Bot Service / Copilot Studio:** Hosting infrastructure

### 8.2 External Dependencies
- **Microsoft Graph API:** SharePoint file access
- **Azure OpenAI Service:** LLM for conversational AI and embeddings
- **Azure Storage:** Vector database for RAG system (or third-party like Pinecone)

### 8.3 Data Dependencies
- **Appendix B Excel Files:** Must follow consistent schema across versions
- **Supporting Documents:** Standardized naming convention in SharePoint folders

---

## 9. Risks and Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| SharePoint API rate limits | Medium | High | Implement caching, optimize API calls |
| Excel schema changes break parser | Medium | High | Version schema validation, admin alerts |
| User adoption lower than expected | Medium | Medium | Training sessions, in-channel promotion |
| LLM hallucination despite safeguards | Low | High | Structured retrieval for critical data, validation layers |
| Security/compliance violations | Low | Critical | Regular audits, least-privilege access, encryption |
| Performance degradation with large files | Medium | Medium | Pagination, incremental loading, file optimization |

---

## 10. Success Criteria and KPIs

### 10.1 Launch Criteria (Go/No-Go)
- [ ] Bot successfully queries at least 3 recent Appendix B versions
- [ ] 95%+ accuracy on test query set (50+ queries)
- [ ] Response time <5 seconds for 90% of queries
- [ ] Security audit passed
- [ ] Admin training completed
- [ ] User documentation published in Teams

### 10.2 Post-Launch KPIs (Monthly Review)
1. **Usage Metrics**
   - Number of active users
   - Queries per user per day
   - Session duration and engagement

2. **Quality Metrics**
   - Query success rate (resolved without escalation)
   - User satisfaction score (thumbs up/down ratio)
   - Error rate and type distribution

3. **Performance Metrics**
   - Average response time
   - API call efficiency
   - System uptime

4. **Business Impact**
   - Time saved per user (self-reported surveys)
   - Reduction in manual file access (SharePoint analytics)
   - Support ticket reduction

---

## 11. Timeline and Milestones

| Phase | Duration | Key Deliverables | Owner |
|-------|----------|------------------|-------|
| **Phase 1: Foundation** | Weeks 1-2 | Architecture design, GitHub repo setup, SharePoint connection | Dev Team |
| **Phase 2: Core Development** | Weeks 3-6 | Excel parser, structured query engine, basic Teams bot | Dev Team |
| **Phase 3: RAG Integration** | Weeks 7-9 | Semantic search, embedding pipeline, comment extraction | AI/ML Team |
| **Phase 4: Testing** | Weeks 10-11 | Unit tests, integration tests, user acceptance testing | QA + Users |
| **Phase 5: Deployment** | Week 12 | Production deployment, monitoring setup, user training | DevOps + Admin |
| **Phase 6: Post-Launch** | Ongoing | Feedback collection, iterative improvements, scaling | Product Owner |

---

## 12. Open Questions and Decisions Needed

1. **Decision Required:** Azure Bot Service vs. Copilot Studio—which platform?
   - **Recommendation:** Copilot Studio for native Teams integration
   
2. **Decision Required:** Vector database choice (Azure AI Search, Pinecone, Weaviate)?
   - **Recommendation:** Azure AI Search for ecosystem consistency

3. **Question:** Should bot support bulk queries (e.g., "Compare rates for 5 lanes")?
   - **Action:** Gather user feedback during UAT

4. **Question:** What level of historical version support is needed (all versions or last 12 months)?
   - **Action:** Confirm with Product Owner

5. **Decision Required:** Logging level and retention policy for compliance?
   - **Action:** Consult with Legal/IT Security

---

## 13. Appendices

### A. Sample User Queries (Test Set)
1. "What is the ocean rate from Shanghai to Los Angeles in version 39?"
2. "Show me carrier comments for the Frankfurt to Detroit lane"
3. "What's the free time for air shipments from Tokyo to Chicago?"
4. "Does a rate exist for Beijing to New York via rail?"
5. "Switch to version 40 and check the Shanghai to LA rate again"
6. "What are shipper comments for lane ID 12345?"
7. "Use the latest version and tell me the 40ft container rate from Hamburg to Savannah"

### B. Glossary
- **Appendix B:** Excel file containing logistics rate tables
- **Free Time:** Number of days cargo can remain at terminal without demurrage charges
- **Lane:** Specific origin-destination route combination
- **RAG:** Retrieval-Augmented Generation (hybrid AI approach)
- **Structured Retrieval:** Direct column/row lookups from data tables
- **Semantic Retrieval:** AI-powered search using embeddings and natural language understanding

### C. References
- Microsoft Graph API Documentation: https://learn.microsoft.com/en-us/graph/
- Azure Bot Service: https://azure.microsoft.com/en-us/products/bot-service/
- Microsoft Copilot Studio: https://www.microsoft.com/en-us/microsoft-copilot/microsoft-copilot-studio

---

**Document Approval:**
- [ ] Product Owner
- [ ] Technical Lead
- [ ] Stakeholder Representatives
- [ ] Security/Compliance Team

**Change Log:**
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-19 | [Author] | Initial PRD creation |

