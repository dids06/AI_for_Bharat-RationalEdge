# Design Document: AI-Powered Behavioral Finance Learning Coach

## 1. System Overview

The AI-Powered Behavioral Finance Learning Coach is a cloud-native serverless application that combines simulated trading, real-time behavioral analysis, and AI-powered personalized learning. The system uses AWS infrastructure to provide scalable, intelligent feedback on trading behavior and cognitive biases.

### Architecture Principles
- **Serverless-First**: Minimize operational overhead using managed AWS services
- **Event-Driven**: Lambda functions triggered by API requests and internal events
- **Stateless Design**: Enable horizontal scaling without session dependencies
- **AI-Powered**: AWS Bedrock for intelligent bias detection and recommendations

## 2. Architecture Overview

### High-Level Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (React SPA)                      │
│         Trading Simulator | Dashboard | Learning Modules     │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS/REST
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    AWS API Gateway                           │
│         Authentication | Rate Limiting | Validation          │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    AWS Lambda Functions                      │
│  Trade Handler | Bias Detection | Recommendations | Auth    │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                      AWS Bedrock                             │
│         Claude 3 - Bias Analysis & Recommendations           │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│              Data Layer (DynamoDB + S3)                      │
│  Users | Portfolios | Trades | Biases | Learning Content    │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow: Trade Execution to Learning Recommendation

1. **User executes trade** → Frontend sends POST /trades to API Gateway
2. **API Gateway** validates JWT, routes to trade-handler Lambda
3. **trade-handler** executes DynamoDB transaction (update portfolio, log trade)
4. **trade-handler** triggers bias-detection-handler asynchronously
5. **bias-detection-handler** fetches user context, invokes AWS Bedrock
6. **AWS Bedrock** analyzes patterns, returns detected biases (JSON)
7. **bias-detection-handler** stores results, triggers recommendation-handler
8. **recommendation-handler** invokes Bedrock for personalized module suggestions
9. **Frontend polls** /insights endpoint, displays bias alerts and recommendations

## 3. Component Design

### 3.1 Frontend (React SPA)

**Technology**: React 18, React Router, Axios, Material-UI/Tailwind, Recharts

**Key Components**:
- **Trading Simulator**: Stock search, order entry, portfolio display, transaction history
- **Dashboard**: Performance charts, bias alerts, risk metrics, learning progress
- **Learning Modules**: Interactive content, quizzes, progress tracking
- **Feedback Display**: Real-time toast notifications, modal explanations

**Authentication Flow**:
1. User logs in → Backend returns JWT token
2. Token stored in localStorage
3. All API requests include `Authorization: Bearer <token>` header
4. Token refresh before expiration

### 3.2 Backend (AWS Lambda Functions)

**auth-handler** (Node.js 18.x, 256 MB, 5s timeout)
- User registration, login, JWT generation/validation
- Password hashing with bcrypt (12 rounds)
- DynamoDB: Users table

**trade-handler** (Node.js 18.x, 512 MB, 10s timeout)
- Validate trade requests (funds, holdings, symbols)
- Execute DynamoDB transaction (update portfolio, log trade)
- Trigger bias-detection-handler asynchronously
- DynamoDB: Portfolios, Trades tables

**bias-detection-handler** (Python 3.11, 1024 MB, 30s timeout)
- Fetch recent trades (last 50), portfolio state, user profile
- Construct Bedrock prompt with trading context
- Invoke Claude 3 for bias pattern analysis
- Parse AI response, store detections
- Trigger recommendation-handler
- DynamoDB: BiasDetections, Trades tables

**recommendation-handler** (Python 3.11, 1024 MB, 30s timeout)
- Fetch detected biases, completed modules, user preferences
- Construct Bedrock prompt for personalized recommendations
- Invoke Claude 3 for module suggestions
- Store recommendations
- DynamoDB: LearningProgress, S3: module catalog

**portfolio-handler** (Node.js 18.x, 256 MB, 5s timeout)
- Retrieve portfolio state, calculate P&L
- DynamoDB: Portfolios table

**risk-analysis-handler** (Node.js 18.x, 512 MB, 10s timeout)
- Calculate concentration, volatility, Sharpe ratio
- Generate risk warnings
- DynamoDB: Portfolios, Trades tables

### 3.3 AI Layer (AWS Bedrock)

**Model**: Claude 3 Sonnet (`anthropic.claude-3-sonnet-20240229-v1:0`)
- 200K token context window
- Strong reasoning for behavioral analysis
- Natural language generation for explanations

**Bias Detection Prompt Structure**:
```
You are an expert in behavioral finance.

User Profile: {risk_tolerance, experience_level, goals}
Recent Trades: {last 50 trades with market context}
Current Portfolio: {holdings, cash, total value}

Task: Identify cognitive biases (loss aversion, confirmation bias, 
anchoring, overconfidence, recency bias, herd behavior).

Output: JSON array with biasName, severity, confidence, evidence, explanation
```

**Recommendation Prompt Structure**:
```
You are a personalized learning coach.

Detected Biases: {bias types and severity}
Completed Modules: {module IDs}
Available Modules: {catalog}

Task: Recommend 3-5 modules addressing detected biases.

Output: JSON array with moduleId, priority, rationale, outcomes, estimatedTime
```

**Error Handling**:
- Exponential backoff retry (3 attempts)
- Fallback to rule-based detection if Bedrock unavailable
- Response validation (JSON schema, confidence threshold >0.7)

### 3.4 Database Design (DynamoDB)

**Users Table**
- PK: userId (String)
- Attributes: email, passwordHash, riskTolerance, experienceLevel, investmentGoals
- GSI: email-index (for login)

**Portfolios Table**
- PK: userId (String)
- Attributes: cashBalance, holdings (Map), totalValue, unrealizedPL, lastUpdated

**Trades Table**
- PK: tradeId (String), SK: timestamp (Number)
- Attributes: userId, symbol, action, quantity, price, marketContext
- GSI: userId-timestamp-index (query trades by user)
- TTL: 1 year retention

**BiasDetections Table**
- PK: detectionId (String), SK: timestamp (Number)
- Attributes: userId, biasType, severity, confidence, evidence, explanation
- GSI: userId-timestamp-index, userId-biasType-index

**LearningProgress Table**
- PK: userId (String), SK: moduleId (String)
- Attributes: status, startedAt, completedAt, quizScore, timeSpent

**Capacity Mode**: On-demand billing (unpredictable hackathon traffic)

### 3.5 Storage (AWS S3)

**learning-content-bucket**
- Learning modules (JSON), images, videos
- Public read access for content
- CloudFront distribution for global delivery

**user-exports-bucket**
- Generated reports, data exports
- Private access, pre-signed URLs (1-hour expiration)
- 30-day lifecycle policy

**application-logs-bucket**
- Lambda logs, audit trails
- 90-day retention, then archive to Glacier

### 3.6 API Gateway

**Base URL**: `https://api.behavioral-finance-coach.com/v1`

**Key Endpoints**:
- `POST /auth/login` - Authenticate user
- `POST /trades` - Execute trade
- `GET /portfolio` - Get portfolio state
- `GET /insights` - Get behavioral insights
- `GET /biases` - Get detected biases
- `GET /modules` - List learning modules
- `GET /recommendations` - Get personalized recommendations

**Configuration**:
- JWT Lambda authorizer for authentication
- Rate limiting: 100 req/min per user, 1000 req/min per IP
- CORS enabled for frontend domain
- Request validation with JSON schemas
- CloudWatch logging and X-Ray tracing

## 4. AWS Architecture Details

### 4.1 Lambda Configuration

**Concurrency**:
- trade-handler: Reserved 50, Max 500
- bias-detection-handler: Reserved 20, Max 100
- portfolio-handler: Reserved 30, Max 300

**Cold Start Optimization**:
- Provisioned concurrency for high-traffic functions
- Connection pooling for DynamoDB/Bedrock clients
- Lightweight dependencies, Lambda layers for shared code

**Monitoring**:
- CloudWatch metrics: invocations, errors, duration, throttles
- Custom metrics: BiasDetected, TradeExecuted
- Structured JSON logging with request IDs

### 4.2 Bedrock Cost Management

**Pricing** (Claude 3 Sonnet):
- Input: $0.003 per 1K tokens
- Output: $0.015 per 1K tokens
- Estimated: ~$0.015 per bias detection

**Optimization**:
- Limit context to 50 recent trades (~3K tokens)
- Cache similar results (30-50% reduction)
- Trigger AI only for significant trades (>$1000)
- Daily budget alerts ($50 threshold)

### 4.3 DynamoDB Optimization

**Query Patterns**:
- Use GSIs for user-specific queries (avoid scans)
- Batch operations for multiple writes
- In-memory caching (1-minute TTL) for hot data

**Transactions**:
- Atomic trade execution (update portfolio + log trade)
- Strong consistency for portfolio reads
- Eventual consistency for analytics

## 5. Security Design

### 5.1 Authentication & Authorization

**JWT Tokens**:
- HS256 algorithm, 24-hour expiration
- Payload: userId, email, role, iat, exp
- Lambda authorizer validates signature and expiration

**Password Security**:
- bcrypt hashing (12 salt rounds)
- Requirements: 8+ chars, uppercase, lowercase, number, special char

### 5.2 Data Protection

**Encryption at Rest**:
- DynamoDB: AWS-managed encryption (SSE)
- S3: Server-side encryption (AES-256)

**Encryption in Transit**:
- HTTPS/TLS 1.2+ for all API communication
- AWS Certificate Manager for SSL certificates

**Input Validation**:
- API Gateway JSON schema validation
- Lambda input sanitization (escape, type checking)
- No SQL injection risk (DynamoDB parameterized queries)

### 5.3 Access Control

**IAM Policies** (Least Privilege):
- Lambda execution roles with specific DynamoDB table permissions
- Bedrock invoke permissions for AI functions only
- S3 bucket policies with user-specific access

**Audit Logging**:
- CloudTrail for AWS API calls
- Application audit log in DynamoDB (user actions, IP, timestamp)

## 6. Scalability & Performance

### 6.1 Auto-Scaling

**Lambda**: Automatic horizontal scaling (500-3000 instances/min)
**DynamoDB**: On-demand mode scales to 40K RCU/WCU per table
**API Gateway**: Handles 10K req/sec by default

### 6.2 Caching Strategy

- **Browser**: Static assets (24-hour cache)
- **CloudFront**: Learning content (24-hour TTL)
- **API Gateway**: Portfolio data (5-minute cache)
- **Lambda**: User profiles (1-minute in-memory cache)

### 6.3 Performance Targets

- API response: <2 seconds (95th percentile)
- Trade execution: <500ms
- Bias detection: <5 seconds
- Dashboard load: <3 seconds

### 6.4 Load Capacity

**Hackathon**: 50-100 concurrent users, 100-200 req/sec
**Production**: 1,000-5,000 concurrent users, 500-2,000 req/sec

## 7. Deployment Architecture

### 7.1 Infrastructure as Code

**AWS SAM** (Serverless Application Model):
- template.yaml defines all resources
- Environments: dev, staging, prod
- Parameter overrides for environment-specific config

### 7.2 CI/CD Pipeline

**GitHub Actions**:
1. **Test**: Run unit tests (Jest, pytest)
2. **Build**: SAM build
3. **Deploy Dev**: Auto-deploy on push to `develop`
4. **Deploy Prod**: Manual approval + smoke tests on push to `main`
5. **Frontend**: Build React app, deploy to S3, invalidate CloudFront

### 7.3 Monitoring

**CloudWatch Dashboards**:
- Lambda metrics (invocations, errors, duration)
- DynamoDB capacity consumption
- Custom business metrics (biases detected, trades executed)

**Alarms**:
- High error rate (>10 errors in 5 min)
- High latency (>5 seconds average)
- Bedrock cost alert (>$100/day)

**X-Ray Tracing**: End-to-end request tracing for performance analysis

## 8. Future Improvements

### 8.1 Real Brokerage Integration
- OAuth with Plaid/Alpaca for read-only account access
- Sync real trades for accurate bias detection
- Regulatory compliance (SEC, FINRA)

### 8.2 Advanced ML Models
- Fine-tune Claude on behavioral finance dataset
- Custom SageMaker models for faster, cheaper inference
- Hybrid approach: custom screening + foundation model explanations

### 8.3 Mobile Applications
- React Native for iOS/Android
- Push notifications for bias alerts
- Biometric authentication
- Offline support with local caching

### 8.4 Social & Gamification
- Leaderboards (bias reduction, learning progress)
- Achievements and badges
- Weekly trading challenges
- Anonymous peer comparison

### 8.5 Advanced Analytics
- Long-term behavioral trend analysis
- Risk-adjusted performance metrics (Sharpe, Sortino)
- PDF report generation (monthly/quarterly)
- Data export (CSV/JSON)

### 8.6 Multi-Language Support
- i18n for frontend (react-i18next)
- Multi-language Bedrock prompts
- Translated learning modules
- Priority: English, Spanish, Mandarin

### 8.7 Institutional Features
- Multi-user management for advisors
- Classroom mode for educators
- White-label branding
- Aggregate analytics across users

---

## Conclusion

This design provides a production-ready blueprint for a serverless, AI-powered behavioral finance learning platform. The architecture leverages AWS managed services for scalability, Bedrock for intelligent insights, and follows security best practices. The modular design enables rapid hackathon development while supporting future growth to production scale.

**Key Strengths**:
- Serverless architecture minimizes operational overhead
- AI-powered personalization via AWS Bedrock
- Scalable from 100 to 10,000+ concurrent users
- Secure by design (encryption, authentication, least privilege)
- Cost-optimized with pay-per-use pricing

**Development Priority** (Hackathon):
1. Core trading simulation (trade-handler, portfolio-handler)
2. Basic bias detection (bias-detection-handler + Bedrock)
3. Simple learning modules (static content in S3)
4. Dashboard with insights display
5. Authentication and API security
