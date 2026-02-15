# Design Document: AstraMentor

## Overview

AstraMentor is a multi-agent AI-powered developer assistant built with a layered architecture. The system consists of a React.js frontend, a Python FastAPI backend, and an SQLite database. The core innovation lies in the Orchestrator pattern, which coordinates three specialized agents (Tutor, Debugger, Verifier) to provide contextual, explainable assistance. A Code Knowledge Graph maintains structured representations of the codebase, enabling agents to provide accurate, file-referenced responses.

The architecture follows a request-response flow: User → Frontend → API → Orchestrator → Agents → Response. Each layer is designed for modularity, testability, and extensibility.

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend (React)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Chat UI      │  │ Code Display │  │ File Browser │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTPS/REST API
┌────────────────────────────┴────────────────────────────────┐
│                    Backend (FastAPI)                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              API Layer (Routes)                      │   │
│  └────────────────────┬─────────────────────────────────┘   │
│  ┌────────────────────┴─────────────────────────────────┐   │
│  │              Orchestrator                            │   │
│  │  ┌─────────────────────────────────────────────┐    │   │
│  │  │  Query Analysis & Agent Routing             │    │   │
│  │  └─────────────────────────────────────────────┘    │   │
│  └────┬──────────────┬──────────────┬──────────────────┘   │
│       │              │              │                       │
│  ┌────┴────┐    ┌────┴────┐    ┌────┴────┐                │
│  │ Tutor   │    │Debugger │    │Verifier │                │
│  │ Agent   │    │ Agent   │    │ Agent   │                │
│  └────┬────┘    └────┬────┘    └────┬────┘                │
│       └──────────────┴──────────────┴─────────┐            │
│  ┌────────────────────────────────────────────┴─────┐      │
│  │       Code Knowledge Graph Service           │      │
│  └────────────────────────────────────────────┬─────┘      │
└────────────────────────────────────────────────┼────────────┘
                                                 │
┌────────────────────────────────────────────────┴────────────┐
│                    SQLite Database                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Users   │  │Conversations│ │  Graph  │  │ Sessions │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

1. **User Query Submission**: User submits query through Frontend chat interface
2. **API Request**: Frontend sends authenticated POST request to `/api/query` endpoint
3. **Authentication**: Backend validates session token and retrieves user context
4. **Orchestration**: Orchestrator analyzes query intent and determines required agents
5. **Agent Execution**: Selected agents execute in parallel or sequence based on dependencies
6. **Knowledge Graph Access**: Agents query Code Knowledge Graph for relevant context
7. **Response Assembly**: Orchestrator combines agent outputs into unified response
8. **Persistence**: Backend stores conversation in Database
9. **Response Delivery**: API returns structured JSON response to Frontend
10. **UI Rendering**: Frontend displays response with syntax highlighting and file references

## Components and Interfaces

### Frontend Components

#### ChatInterface Component
```typescript
interface ChatInterfaceProps {
  sessionToken: string;
  onQuerySubmit: (query: string) => Promise<void>;
}

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  fileReferences?: FileReference[];
  agentAttribution?: AgentAttribution[];
}

interface FileReference {
  filePath: string;
  lineStart: number;
  lineEnd: number;
  snippet: string;
}

interface AgentAttribution {
  agentType: 'tutor' | 'debugger' | 'verifier';
  section: string;
  confidence: number;
}
```

#### CodeDisplay Component
```typescript
interface CodeDisplayProps {
  code: string;
  language: string;
  lineNumbers: boolean;
  highlightLines?: number[];
}
```

### Backend API Endpoints

#### Authentication Endpoints
```python
POST /api/auth/login
Request: { "username": str, "password": str }
Response: { "sessionToken": str, "userId": str, "expiresAt": datetime }

POST /api/auth/logout
Request: { "sessionToken": str }
Response: { "success": bool }
```

#### Query Endpoints
```python
POST /api/query
Request: {
  "sessionToken": str,
  "query": str,
  "context": Optional[Dict[str, Any]]
}
Response: {
  "queryId": str,
  "response": ResponseObject,
  "processingTime": float
}

interface ResponseObject:
  content: str
  agentResponses: List[AgentResponse]
  fileReferences: List[FileReference]
  explanation: str
```

#### History Endpoints
```python
GET /api/history?sessionToken={token}&page={n}&limit={m}
Response: {
  "conversations": List[Conversation],
  "totalCount": int,
  "page": int
}
```

#### Knowledge Graph Endpoints
```python
POST /api/knowledge-graph/index
Request: {
  "sessionToken": str,
  "repositoryPath": str
}
Response: {
  "jobId": str,
  "status": "queued" | "processing" | "completed"
}

GET /api/knowledge-graph/query?entity={name}&type={type}
Response: {
  "entities": List[CodeEntity],
  "relationships": List[Relationship]
}
```

### Orchestrator Component

```python
class Orchestrator:
    def __init__(
        self,
        tutor_agent: TutorAgent,
        debugger_agent: DebuggerAgent,
        verifier_agent: VerifierAgent,
        knowledge_graph: KnowledgeGraphService
    ):
        self.agents = {
            "tutor": tutor_agent,
            "debugger": debugger_agent,
            "verifier": verifier_agent
        }
        self.knowledge_graph = knowledge_graph
    
    def analyze_intent(self, query: str) -> List[str]:
        """
        Analyzes query to determine which agents should handle it.
        Returns list of agent names.
        """
        pass
    
    def route_query(
        self,
        query: str,
        user_context: UserContext
    ) -> Response:
        """
        Routes query to appropriate agents and assembles response.
        """
        pass
    
    def combine_responses(
        self,
        agent_responses: Dict[str, AgentResponse]
    ) -> Response:
        """
        Combines multiple agent responses into unified response.
        """
        pass
```

### Agent Interfaces

```python
class BaseAgent(ABC):
    def __init__(self, knowledge_graph: KnowledgeGraphService):
        self.knowledge_graph = knowledge_graph
    
    @abstractmethod
    def process(
        self,
        query: str,
        context: QueryContext
    ) -> AgentResponse:
        """Process query and return agent-specific response."""
        pass
    
    def get_code_context(
        self,
        entity_name: str
    ) -> List[CodeEntity]:
        """Retrieve relevant code context from knowledge graph."""
        return self.knowledge_graph.query(entity_name)

class TutorAgent(BaseAgent):
    def process(
        self,
        query: str,
        context: QueryContext
    ) -> AgentResponse:
        """
        Generates educational explanations with examples.
        """
        pass
    
    def generate_examples(
        self,
        concept: str
    ) -> List[CodeExample]:
        """Generate code examples for concept."""
        pass

class DebuggerAgent(BaseAgent):
    def process(
        self,
        query: str,
        context: QueryContext
    ) -> AgentResponse:
        """
        Analyzes errors and provides debugging suggestions.
        """
        pass
    
    def analyze_error(
        self,
        error_info: ErrorInfo
    ) -> List[DebugSuggestion]:
        """Analyze error and generate suggestions."""
        pass

class VerifierAgent(BaseAgent):
    def process(
        self,
        query: str,
        context: QueryContext
    ) -> AgentResponse:
        """
        Verifies code correctness and best practices.
        """
        pass
    
    def verify_code(
        self,
        code: str,
        language: str
    ) -> VerificationReport:
        """Verify code and generate report."""
        pass
```

### Code Knowledge Graph Service

```python
class KnowledgeGraphService:
    def __init__(self, db: Database):
        self.db = db
    
    def index_repository(
        self,
        repo_path: str
    ) -> IndexingJob:
        """
        Indexes repository and builds knowledge graph.
        """
        pass
    
    def parse_file(
        self,
        file_path: str
    ) -> List[CodeEntity]:
        """
        Parses file and extracts code entities.
        """
        pass
    
    def build_relationships(
        self,
        entities: List[CodeEntity]
    ) -> List[Relationship]:
        """
        Builds relationships between code entities.
        """
        pass
    
    def query(
        self,
        entity_name: str,
        entity_type: Optional[str] = None
    ) -> List[CodeEntity]:
        """
        Queries knowledge graph for entities.
        """
        pass
    
    def get_dependencies(
        self,
        entity_id: str
    ) -> List[CodeEntity]:
        """
        Retrieves dependencies for given entity.
        """
        pass

class CodeEntity:
    id: str
    name: str
    type: str  # 'function', 'class', 'variable', 'import'
    file_path: str
    line_start: int
    line_end: int
    signature: Optional[str]
    docstring: Optional[str]
    
class Relationship:
    source_id: str
    target_id: str
    relationship_type: str  # 'calls', 'imports', 'inherits', 'uses'
```

## Data Models

### Database Schema

```sql
-- Users table
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

-- Sessions table
CREATE TABLE sessions (
    token TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Conversations table
CREATE TABLE conversations (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    query TEXT NOT NULL,
    response TEXT NOT NULL,
    agent_assignments TEXT NOT NULL,  -- JSON array
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processing_time REAL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Code entities table
CREATE TABLE code_entities (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    type TEXT NOT NULL,
    file_path TEXT NOT NULL,
    line_start INTEGER NOT NULL,
    line_end INTEGER NOT NULL,
    signature TEXT,
    docstring TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Relationships table
CREATE TABLE relationships (
    id TEXT PRIMARY KEY,
    source_id TEXT NOT NULL,
    target_id TEXT NOT NULL,
    relationship_type TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (source_id) REFERENCES code_entities(id) ON DELETE CASCADE,
    FOREIGN KEY (target_id) REFERENCES code_entities(id) ON DELETE CASCADE
);

-- Indexes for performance
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
CREATE INDEX idx_conversations_user_id ON conversations(user_id);
CREATE INDEX idx_conversations_created_at ON conversations(created_at);
CREATE INDEX idx_code_entities_name ON code_entities(name);
CREATE INDEX idx_code_entities_type ON code_entities(type);
CREATE INDEX idx_code_entities_file_path ON code_entities(file_path);
CREATE INDEX idx_relationships_source_id ON relationships(source_id);
CREATE INDEX idx_relationships_target_id ON relationships(target_id);
```

### Python Data Models

```python
from pydantic import BaseModel
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum

class AgentType(str, Enum):
    TUTOR = "tutor"
    DEBUGGER = "debugger"
    VERIFIER = "verifier"

class User(BaseModel):
    id: str
    username: str
    password_hash: str
    created_at: datetime
    last_login: Optional[datetime]

class Session(BaseModel):
    token: str
    user_id: str
    created_at: datetime
    expires_at: datetime

class QueryContext(BaseModel):
    user_id: str
    session_token: str
    conversation_history: List[str]
    repository_path: Optional[str]

class AgentResponse(BaseModel):
    agent_type: AgentType
    content: str
    confidence: float
    file_references: List[FileReference]
    explanation: str
    processing_time: float

class Response(BaseModel):
    query_id: str
    content: str
    agent_responses: List[AgentResponse]
    file_references: List[FileReference]
    explanation: str
    processing_time: float

class Conversation(BaseModel):
    id: str
    user_id: str
    query: str
    response: str
    agent_assignments: List[AgentType]
    created_at: datetime
    processing_time: float

class CodeEntity(BaseModel):
    id: str
    name: str
    type: str
    file_path: str
    line_start: int
    line_end: int
    signature: Optional[str]
    docstring: Optional[str]

class Relationship(BaseModel):
    id: str
    source_id: str
    target_id: str
    relationship_type: str
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication and Session Management Properties

**Property 1: Valid authentication creates session**
*For any* valid username and password combination, authenticating should create a session token that is stored in the database and returned to the user.
**Validates: Requirements 1.1**

**Property 2: Invalid authentication rejects access**
*For any* invalid credentials (wrong password, non-existent username, malformed input), authentication should fail and return an appropriate error message without creating a session.
**Validates: Requirements 1.2**

**Property 3: Session validation precedes request processing**
*For any* authenticated API request, the backend should validate the session token exists and is not expired before processing the request.
**Validates: Requirements 1.3**

**Property 4: Expired tokens are rejected**
*For any* session token that is expired or invalid, requests using that token should be rejected with an authentication error.
**Validates: Requirements 1.4**

**Property 5: Logout invalidates session**
*For any* active session, logging out should invalidate the session token such that subsequent requests with that token are rejected.
**Validates: Requirements 1.5**

### Query Processing and Routing Properties

**Property 6: Query submission returns acknowledgment**
*For any* user query submitted through the API, the system should accept the query and return an acknowledgment with a query ID.
**Validates: Requirements 2.1**

**Property 7: Intent analysis routes to correct agents**
*For any* query with identifiable intent (educational, debugging, verification), the Orchestrator should route it to the appropriate agent(s) matching that intent.
**Validates: Requirements 2.2**

**Property 8: Multi-agent coordination for complex queries**
*For any* query requiring multiple agent capabilities, the Orchestrator should invoke all necessary agents and combine their responses.
**Validates: Requirements 2.3**

**Property 9: Agent assignments are returned**
*For any* completed query routing, the response should include which agents were assigned to handle the query.
**Validates: Requirements 2.4**

**Property 10: Unintelligible queries request clarification**
*For any* query that cannot be parsed or understood, the Orchestrator should return a clarification request rather than attempting to process it.
**Validates: Requirements 2.5**

### Tutor Agent Properties

**Property 11: Educational responses include code examples**
*For any* educational query processed by the Tutor Agent, the response should contain at least one code example demonstrating the concept.
**Validates: Requirements 3.1**

**Property 12: Explanations reference knowledge graph when applicable**
*For any* Tutor Agent response where relevant code context exists in the knowledge graph, the response should include file references from the graph.
**Validates: Requirements 3.2**

**Property 13: Tutor responses include learning resources**
*For any* Tutor Agent response, the response should include references to documentation or learning resources.
**Validates: Requirements 3.4**

**Property 14: Generated code examples are syntactically valid**
*For any* code example generated by the Tutor Agent, the code should parse successfully in the target programming language without syntax errors.
**Validates: Requirements 3.5**

### Debugger Agent Properties

**Property 15: Error analysis identifies root causes**
*For any* error information provided to the Debugger Agent, the agent should analyze the error and identify at least one potential root cause.
**Validates: Requirements 4.1**

**Property 16: Debugging uses knowledge graph context**
*For any* error analysis where relevant code exists in the knowledge graph, the Debugger Agent should query the graph to understand context and dependencies.
**Validates: Requirements 4.2**

**Property 17: Debug suggestions include file locations**
*For any* debugging suggestion generated by the Debugger Agent, the suggestion should include specific file paths and line numbers.
**Validates: Requirements 4.3**

**Property 18: Multiple causes are explained**
*For any* error with multiple potential root causes, the Debugger Agent should explain each possibility with supporting evidence.
**Validates: Requirements 4.5**

### Verifier Agent Properties

**Property 19: Code verification analyzes correctness**
*For any* code submitted for verification, the Verifier Agent should analyze it against correctness criteria and return findings.
**Validates: Requirements 5.1**

**Property 20: Anti-patterns and vulnerabilities are detected**
*For any* code containing known anti-patterns or security vulnerabilities, the Verifier Agent should detect and report them.
**Validates: Requirements 5.2**

**Property 21: Verification reports are structured by severity**
*For any* verification report, findings should be categorized by severity levels (e.g., critical, warning, info).
**Validates: Requirements 5.3**

**Property 22: Verification reports include file references**
*For any* verification finding, the report should include the specific file path and line numbers where the issue was found.
**Validates: Requirements 5.4**

**Property 23: Improvement suggestions include code examples**
*For any* improvement suggestion in a verification report, the suggestion should include concrete code examples demonstrating the recommended change.
**Validates: Requirements 5.5**

### Code Knowledge Graph Properties

**Property 24: Repository indexing creates graph entities**
*For any* codebase indexed, the system should parse source files and create code entities (functions, classes, imports) in the knowledge graph.
**Validates: Requirements 6.1**

**Property 25: Graph construction identifies entity types**
*For any* indexed code file, the system should identify and categorize entities as functions, classes, imports, or dependencies.
**Validates: Requirements 6.2**

**Property 26: Graph updates maintain relationships**
*For any* knowledge graph update, existing relationships between entities should be preserved unless the code changes affect those relationships.
**Validates: Requirements 6.3**

**Property 27: Graph persistence in database**
*For any* constructed knowledge graph, all entities and relationships should be persisted in the database and retrievable in subsequent queries.
**Validates: Requirements 6.4**

**Property 28: Incremental graph updates**
*For any* modified code file, only the affected entities and their relationships should be updated in the knowledge graph, leaving unaffected portions unchanged.
**Validates: Requirements 6.5**

### Knowledge Graph Querying Properties

**Property 29: Context requests query the graph**
*For any* agent request for code context, the system should query the knowledge graph for relevant entities.
**Validates: Requirements 7.1**

**Property 30: Multi-criteria graph search**
*For any* knowledge graph query, the system should support searching by function name, class name, file path, and dependency relationships.
**Validates: Requirements 7.2**

**Property 31: Graph results include file locations**
*For any* knowledge graph query result, each returned entity should include its file path and line numbers.
**Validates: Requirements 7.4**

### Explainable AI Response Properties

**Property 32: Responses include reasoning explanations**
*For any* agent-generated response, the response should include an explanation section describing the reasoning process used.
**Validates: Requirements 8.1**

**Property 33: Code references include complete location data**
*For any* response that references code, the response should include file paths, line numbers, and relevant code snippets.
**Validates: Requirements 8.2**

**Property 34: Suggestions explain trade-offs**
*For any* response containing suggestions, each suggestion should explain both benefits and trade-offs.
**Validates: Requirements 8.3**

**Property 35: Knowledge graph sources are cited**
*For any* response that uses data from the knowledge graph, the response should cite which graph entities were used in the analysis.
**Validates: Requirements 8.4**

**Property 36: Multi-agent responses show attribution**
*For any* response involving multiple agents, each section should be clearly attributed to its source agent.
**Validates: Requirements 8.5**

### Frontend Properties

**Property 37: Code snippets have syntax highlighting**
*For any* response containing code snippets displayed in the frontend, the code should be rendered with syntax highlighting appropriate to the language.
**Validates: Requirements 9.2**

**Property 38: File references are clickable**
*For any* response containing file references displayed in the frontend, the file paths should be rendered as clickable links.
**Validates: Requirements 9.3**

**Property 39: Agent attribution is displayed**
*For any* response displayed in the frontend, agent attribution should be visible for each response section.
**Validates: Requirements 9.4**

### API Communication Properties

**Property 40: RESTful API conventions**
*For any* API request, the system should use appropriate HTTP methods following REST conventions (GET for retrieval, POST for creation, etc.).
**Validates: Requirements 10.1**

**Property 41: JSON response format**
*For any* API response, the response body should be valid JSON that can be parsed without errors.
**Validates: Requirements 10.2**

**Property 42: Failed requests return appropriate status codes**
*For any* failed API request, the response should include an appropriate HTTP status code (4xx for client errors, 5xx for server errors) and an error message.
**Validates: Requirements 10.3**

**Property 43: Request timeout handling**
*For any* API request that exceeds the configured timeout limit, the system should return a timeout error response.
**Validates: Requirements 10.4**

**Property 44: Streaming uses chunked encoding**
*For any* streaming API response, the system should use chunked transfer encoding to enable progressive display.
**Validates: Requirements 10.5**

### Conversation History Properties

**Property 45: Query processing stores conversations**
*For any* processed query, the system should store both the query and response in the database.
**Validates: Requirements 11.1**

**Property 46: Conversations associate with users**
*For any* stored conversation, it should be associated with the authenticated user's session and retrievable only by that user.
**Validates: Requirements 11.2**

**Property 47: History retrieval is chronologically ordered**
*For any* conversation history request, the returned conversations should be ordered by timestamp (most recent first or oldest first as specified).
**Validates: Requirements 11.3**

**Property 48: Conversation metadata is complete**
*For any* stored conversation, the database record should include timestamp, agent assignments, and referenced files as metadata.
**Validates: Requirements 11.4**

**Property 49: History pagination works correctly**
*For any* paginated history request, the system should return the correct page of results with accurate total count and page information.
**Validates: Requirements 11.5**

### Database Properties

**Property 50: User credentials are stored**
*For any* created user account, the database should store the username and authentication credentials.
**Validates: Requirements 12.1**

**Property 51: Conversation pairs are persisted**
*For any* stored conversation, the database should persist both the query and response as a pair.
**Validates: Requirements 12.2**

**Property 52: Graph data is persisted**
*For any* knowledge graph entity and relationship, the data should be persisted in the database.
**Validates: Requirements 12.3**

**Property 53: SQL injection prevention**
*For any* database operation with user input, the system should use parameterized queries such that SQL injection attempts do not execute malicious code.
**Validates: Requirements 12.4**

**Property 54: Referential integrity is enforced**
*For any* attempt to violate referential integrity (e.g., deleting a user with existing conversations), the database should enforce constraints and prevent the operation or cascade appropriately.
**Validates: Requirements 12.5**

### Error Handling Properties

**Property 55: Agent errors are logged and user-friendly**
*For any* agent error, the system should log detailed error information and return a user-friendly error message to the client.
**Validates: Requirements 13.1**

**Property 56: Partial agent failure allows continuation**
*For any* multi-agent query where one agent fails, the Orchestrator should continue processing with the remaining agents and return partial results.
**Validates: Requirements 13.2**

**Property 57: Database unavailability handling**
*For any* operation when the database is unavailable, the system should return an error response and queue the operation for retry when the database becomes available.
**Validates: Requirements 13.3**

**Property 58: Detailed error logging**
*For any* error occurrence, the system should log detailed information including stack traces, context, and timestamps for debugging purposes.
**Validates: Requirements 13.5**

### Performance Properties

**Property 59: Simple query response time**
*For any* simple query (single agent, no complex graph queries), the system should return a response within 2 seconds.
**Validates: Requirements 14.1**

**Property 60: Complex query response time**
*For any* complex query requiring multiple agents, the system should return a response within 5 seconds.
**Validates: Requirements 14.2**

**Property 61: Graph query response time**
*For any* knowledge graph query, the system should return results within 500 milliseconds.
**Validates: Requirements 14.3**

**Property 62: Concurrent session support**
*For any* load scenario with up to 10 concurrent user sessions, the system should maintain response times within acceptable limits without performance degradation.
**Validates: Requirements 14.4**

**Property 63: Incremental codebase indexing**
*For any* large codebase indexing operation, the system should process files incrementally such that the operation does not block other requests.
**Validates: Requirements 14.5**

### Security Properties

**Property 64: Password hashing**
*For any* stored password, the system should hash it using a secure algorithm (e.g., bcrypt, Argon2) such that the plaintext password is not recoverable from the database.
**Validates: Requirements 15.1**

**Property 65: HTTPS encryption**
*For any* API communication, the system should use HTTPS encryption to protect data in transit.
**Validates: Requirements 15.2**

**Property 66: Input validation and sanitization**
*For any* user input, the system should validate and sanitize it before processing to prevent injection attacks and malformed data.
**Validates: Requirements 15.3**

**Property 67: Authorization enforcement**
*For any* data access operation, the system should verify the requesting user has authorization to access that data and reject unauthorized requests.
**Validates: Requirements 15.4**

**Property 68: Sensitive data protection in logs**
*For any* error log or system log, sensitive information (passwords, tokens, personal data) should not be included in the log output.
**Validates: Requirements 15.5**

## Error Handling

### Error Categories

1. **Authentication Errors**
   - Invalid credentials
   - Expired session tokens
   - Missing authentication headers
   - Response: HTTP 401 with error message

2. **Authorization Errors**
   - Accessing another user's data
   - Insufficient permissions
   - Response: HTTP 403 with error message

3. **Validation Errors**
   - Malformed requests
   - Missing required fields
   - Invalid data types
   - Response: HTTP 400 with detailed validation errors

4. **Agent Processing Errors**
   - Agent timeout
   - Agent internal error
   - Unsupported query type
   - Response: HTTP 500 with user-friendly message, detailed logging

5. **Database Errors**
   - Connection failures
   - Query timeouts
   - Constraint violations
   - Response: HTTP 503 with retry guidance

6. **Knowledge Graph Errors**
   - Indexing failures
   - Query errors
   - Graph corruption
   - Response: HTTP 500 with error details

### Error Handling Strategy

**Graceful Degradation**:
- If one agent fails in a multi-agent query, return partial results from successful agents
- If knowledge graph is unavailable, agents operate without code context
- If database is temporarily unavailable, queue write operations for retry

**Error Logging**:
- All errors logged with severity levels (DEBUG, INFO, WARNING, ERROR, CRITICAL)
- Include request ID, user ID, timestamp, stack trace, and context
- Separate logs for security events (authentication failures, authorization violations)

**User Communication**:
- Return user-friendly error messages without exposing internal details
- Provide actionable guidance (e.g., "Please try again" vs "Check your credentials")
- Include support contact information for persistent errors

**Retry Logic**:
- Exponential backoff for database connection retries
- Maximum 3 retry attempts for transient failures
- Circuit breaker pattern for external dependencies

## Testing Strategy

### Dual Testing Approach

AstraMentor requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific authentication scenarios (valid login, invalid password, expired token)
- Edge cases (empty queries, malformed JSON, special characters)
- Integration between components (Orchestrator → Agents, Agents → Knowledge Graph)
- Error conditions (database unavailable, agent timeout)

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random valid/invalid credentials to test authentication properties
- Generate random queries to test routing and response properties
- Generate random code samples to test verification and knowledge graph properties
- Each property test runs minimum 100 iterations to ensure comprehensive coverage

### Property-Based Testing Configuration

**Framework**: Use `hypothesis` for Python backend testing, `fast-check` for TypeScript frontend testing

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: astra-mentor, Property {number}: {property_text}**
- Seed-based reproducibility for failed test cases
- Shrinking enabled to find minimal failing examples

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st
import pytest

@given(
    username=st.text(min_size=1, max_size=50),
    password=st.text(min_size=8, max_size=100)
)
def test_property_1_valid_authentication_creates_session(username, password):
    """
    Feature: astra-mentor, Property 1: Valid authentication creates session
    
    For any valid username and password combination, authenticating should
    create a session token that is stored in the database and returned to the user.
    """
    # Create user with credentials
    user = create_user(username, password)
    
    # Authenticate
    response = authenticate(username, password)
    
    # Verify session token returned
    assert response.session_token is not None
    
    # Verify session stored in database
    session = db.get_session(response.session_token)
    assert session is not None
    assert session.user_id == user.id
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 68 correctness properties implemented as property tests
- **Integration Test Coverage**: All API endpoints tested with realistic scenarios
- **Performance Test Coverage**: All performance properties (59-63) validated under load

### Testing Phases

1. **Component Testing**: Test individual components in isolation
2. **Integration Testing**: Test component interactions
3. **Property Testing**: Verify universal properties across generated inputs
4. **Performance Testing**: Validate response time and concurrency properties
5. **Security Testing**: Verify authentication, authorization, and input validation properties
6. **End-to-End Testing**: Test complete user workflows through the UI

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run performance tests nightly
- Run security tests weekly
- Monitor test execution time and optimize slow tests
