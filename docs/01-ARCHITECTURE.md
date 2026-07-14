# BlackCat AI CMS - System Architecture

## Overview

BlackCat AI CMS is a modular, AI-powered content creation platform designed to accelerate content creation from 2 hours to under 5 minutes. The system follows a microservices-ready architecture with clear separation of concerns.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend Layer                           │
│                   (Next.js / React + TailwindCSS)               │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Dashboard │ Idea Vault │ Pattern Analyzer │ Series Manager      │
│  Content Calendar │ Analytics │ AI Coach │ Experiment Manager    │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│                         API Gateway Layer                        │
│                    (FastAPI + Authentication)                   │
├─────────────────────────────────────────────────────────────────┤
│                         Service Layer                            │
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  │  Idea Service    │  │ Pattern Service  │  │  Writer Service  │
│  │                  │  │                  │  │                  │
│  │ - Store ideas    │  │ - Analyze        │  │ - Generate       │
│  │ - Categorize     │  │   patterns       │  │   content        │
│  │ - Search         │  │ - Extract rules  │  │ - Multiple       │
│  │ - Export         │  │ - Store patterns │  │   formats        │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  │ Template Service │  │ Caption Service  │  │ Scheduler Service│
│  │                  │  │                  │  │                  │
│  │ - Generate       │  │ - Multi-length   │  │ - Schedule posts │
│  │   media          │  │   captions       │  │ - Multi-platform │
│  │ - Reel builder   │  │ - Keywords       │  │ - Timezone aware │
│  │ - Story builder  │  │ - Emojis & CTA   │  │ - Draft queue    │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘
│                                                                   │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  │ Analytics Service│  │ Experiment Mgr   │  │ AI Coach Service │
│  │                  │  │                  │  │                  │
│  │ - Track metrics  │  │ - A/B testing    │  │ - Weekly reports │
│  │ - Performance    │  │ - Winner detection│  │ - Recommendations
│  │   analysis       │  │ - Results storage│  │ - Insights       │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│                    Integration Layer                             │
│                                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │  OpenAI  │ │  Claude  │ │  Gemini  │ │  Ollama  │           │
│  │  API     │ │  API     │ │  API     │ │  (Local) │           │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│                                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │Instagram │ │ Threads  │ │LinkedIn  │ │   X      │           │
│  │  API     │ │  API     │ │  API     │ │  API     │           │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │            External Services (Future)                    │  │
│  │  Reddit │ X Scraper │ YouTube │ n8n Automation         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│                     Data Layer                                   │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  PostgreSQL Database                     │  │
│  │  (SQLAlchemy ORM - Migration from SQLite)               │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              AWS S3 / Cloud Storage                      │  │
│  │  (Templates, Generated Assets, Media Files)             │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│                   Infrastructure Layer                           │
│                                                                   │
│  Docker Containers → AWS ECS / Railway Deployment               │
│  GitHub Actions for CI/CD                                        │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

## Component Architecture

### Frontend (Next.js/React)

**Purpose**: User-facing interface for content creators

**Key Pages**:
- Dashboard (overview, quick stats)
- Idea Vault (idea management)
- Pattern Library (pattern discovery)
- Content Creator (AI-powered writing)
- Series Manager (series configuration)
- Template Gallery (media templates)
- Content Calendar (scheduling view)
- Analytics Dashboard (performance metrics)
- Experiment Manager (A/B testing)
- AI Coach (recommendations)

**Technologies**:
- Next.js 14+ (App Router)
- React 18+
- TailwindCSS for styling
- React Query for state management
- Recharts for analytics visualization

### Backend (FastAPI)

**Purpose**: Business logic, AI orchestration, external integrations

**Key Components**:
- API Gateway (authentication, rate limiting, logging)
- Service Controllers (route handlers)
- Business Logic Layer (service implementations)
- Data Access Layer (repository pattern)
- Integration Manager (3rd party APIs)
- Queue Manager (async tasks)

**Technologies**:
- Python 3.11+
- FastAPI
- SQLAlchemy ORM
- Pydantic for validation
- Celery/Redis for async tasks (future)

### Database

**Schema Layers**:
1. **User & Authentication**: Users, OAuth tokens, preferences
2. **Content**: Ideas, Patterns, Series, Posts, Captions
3. **Media**: Templates, Generated assets, Audio preferences
4. **Experiments**: Experiments, Results, A/B test configurations
5. **Analytics**: Post metrics, engagement data, performance tracking
6. **Audit**: Change logs, activity history

**Database Progression**:
- Phase 1: SQLite (development)
- Phase 2: PostgreSQL (production)

### Storage

**AWS S3 Structure**:
```
blackcat-ai/
  ├── templates/          # Template library
  ├── generated/          # Generated content
  │   ├── images/
  │   ├── videos/
  │   └── carousels/
  ├── assets/             # User uploaded assets
  └── exports/            # Exported content
```

## Data Flow

### Content Creation Flow

```
User Input
    ↓
Theme/Keywords
    ↓
[AI Writer Service]
    ↓
Generate Multiple Options
    ├── 10 Black Cat Files
    ├── 5 Carousel Ideas
    ├── 5 Tweets
    ├── 3 Threads
    └── 5 Captions
    ↓
[Template Service]
    ↓
Create Media Assets
    ├── PNG
    ├── MP4
    └── Carousel
    ↓
[Caption Service]
    ↓
Add Captions
    ├── Keywords
    ├── Emojis
    ├── CTA
    └── Hashtags
    ↓
[Scheduler Service]
    ↓
Schedule Across Platforms
    ├── Instagram
    ├── Threads
    ├── LinkedIn
    └── X
    ↓
Published
```

### Analytics Flow

```
Posted Content
    ↓
[Metrics Collection]
    ├── Views
    ├── Likes
    ├── Comments
    ├── Shares
    ├── Saves
    └── Watch Time
    ↓
[Analytics Service]
    ↓
Store & Process
    ↓
[AI Coach Service]
    ↓
Generate Insights
    ├── Performance Analysis
    ├── Pattern Recognition
    ├── Topic Analysis
    └── Recommendations
```

## API Structure

### Core Endpoints

```
/api/v1/
├── /auth/
│   ├── POST   /login
│   ├── POST   /logout
│   └── GET    /user
│
├── /ideas/
│   ├── GET    /
│   ├── POST   /
│   ├── GET    /{id}
│   ├── PUT    /{id}
│   └── DELETE /{id}
│
├── /patterns/
│   ├── GET    /
│   ├── POST   /analyze
│   ├── GET    /{id}
│   └── PUT    /{id}
│
├── /writer/
│   ├── POST   /generate
│   └── GET    /history
│
├── /templates/
│   ├── GET    /
│   ├── POST   /create
│   └── GET    /{id}
│
├── /captions/
│   ├── POST   /generate
│   └── GET    /history
│
├── /schedule/
│   ├── GET    /calendar
│   ├── POST   /post
│   ├── PUT    /{id}
│   └── DELETE /{id}
│
├── /analytics/
│   ├── GET    /dashboard
│   ├── GET    /post/{id}
│   └── POST   /sync
│
├── /experiments/
│   ├── GET    /
│   ├── POST   /create
│   ├── GET    /{id}
│   └── PUT    /{id}/result
│
└── /coach/
    ├── GET    /weekly-report
    └── GET    /recommendations
```

## Security Architecture

### Authentication & Authorization

- **Google OAuth**: Primary authentication method
- **JWT Tokens**: Session management
- **Rate Limiting**: Per-user API quotas
- **API Keys**: For external integrations
- **CORS**: Cross-origin protection

### Data Protection

- **Encryption at Rest**: S3 encryption
- **Encryption in Transit**: HTTPS/TLS
- **Database Security**: Parameterized queries (SQLAlchemy)
- **Secrets Management**: Environment variables + HashiCorp Vault (future)

## Deployment Architecture

### Development
- Local Docker containers
- SQLite database
- Ollama for local AI (optional)

### Staging
- Docker Compose setup
- PostgreSQL database
- AWS S3 (test bucket)

### Production
- AWS ECS with Fargate
- PostgreSQL RDS
- AWS S3 with CloudFront CDN
- Application Load Balancer
- Auto-scaling based on load

## Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, TailwindCSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL (SQLAlchemy ORM) |
| Cache | Redis (future) |
| Storage | AWS S3 |
| AI/ML | OpenAI, Claude, Gemini, Ollama |
| Automation | n8n, GitHub Actions |
| Deployment | Docker, AWS ECS, Railway |
| Monitoring | (To be defined) |
| Logging | (To be defined) |

## Scalability Considerations

1. **Horizontal Scaling**: Stateless API servers behind load balancer
2. **Database Scaling**: Read replicas for analytics queries
3. **Caching**: Redis for frequently accessed data
4. **Async Processing**: Background jobs for heavy tasks
5. **CDN**: CloudFront for media delivery
6. **Rate Limiting**: Prevent abuse and manage resources

## Integration Points

### AI Services
- OpenAI GPT-4 (primary)
- Claude API (alternative)
- Gemini API (alternative)
- Ollama (local, offline-capable)

### Social Media
- Instagram Graph API
- Threads API
- LinkedIn API
- X (Twitter) API

### Future Integrations
- Reddit API (scraper)
- YouTube API (transcripts)
- TikTok API (if available)

## Monitoring & Observability

- Application logs (structured JSON)
- Error tracking (Sentry)
- Performance monitoring (New Relic)
- Uptime monitoring
- API analytics

## Disaster Recovery

- Database backups (daily)
- Point-in-time recovery
- S3 versioning
- Multi-region failover (future)
