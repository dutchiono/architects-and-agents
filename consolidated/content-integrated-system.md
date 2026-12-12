# Content Integrated System

Unified content management platform combining marketing materials, product documentation, and support knowledge base into a cohesive content ecosystem.

## Overview

The Content Integrated System merges three content-focused system architects:

- **Marketing System Architect**: Campaign content, promotional materials, brand assets, and marketing automation
- **Product System Architect (Content)**: Product documentation, technical specs, release notes, and changelog
- **Support System Architect (Knowledge Base)**: Help articles, FAQs, troubleshooting guides, and self-service resources

## Architecture Diagram

```mermaid
graph TB
    subgraph "Content Sources"
        Writers[Content Writers]
        Marketing[Marketing Team]
        Support[Support Team]
        Product[Product Team]
    end
    
    subgraph "Content Integrated System"
        subgraph "Content Management"
            CMS[Headless CMS]
            Editor[WYSIWYG Editor]
            Versioning[Version Control]
            Workflow[Approval Workflow]
        end
        
        subgraph "Asset Management"
            DAM[Digital Asset Manager]
            MediaLib[Media Library]
            CDN[CDN Distribution]
        end
        
        subgraph "Search & Discovery"
            FullText[Full-Text Search]
            Taxonomy[Taxonomy Engine]
            Recommendations[Content Recommendations]
        end
        
        subgraph "Publishing"
            WebPublisher[Web Publisher]
            APIPublisher[API Publisher]
            EmailPublisher[Email Publisher]
        end
    end
    
    subgraph "Content Delivery"
        Website[Marketing Website]
        DocsSite[Documentation Portal]
        HelpCenter[Help Center]
        API[Content API]
    end
    
    subgraph "Data Layer"
        ContentDB[(Content DB)]
        AssetStore[(S3 Storage)]
        SearchIndex[(Elasticsearch)]
        Cache[(Redis Cache)]
    end
    
    Writers --> Editor
    Marketing --> Editor
    Support --> Editor
    Product --> Editor
    
    Editor --> CMS
    CMS --> Versioning
    CMS --> Workflow
    
    CMS --> ContentDB
    CMS --> FullText
    
    DAM --> MediaLib
    MediaLib --> AssetStore
    MediaLib --> CDN
    
    Workflow --> WebPublisher
    Workflow --> APIPublisher
    Workflow --> EmailPublisher
    
    WebPublisher --> Website
    APIPublisher --> API
    WebPublisher --> DocsSite
    WebPublisher --> HelpCenter
    
    FullText --> SearchIndex
    SearchIndex --> Cache
```

## Tech Stack

### Core Platform
- **CMS**: Strapi 4 (Headless CMS) / Contentful
- **Frontend**: Next.js 14 with React Server Components
- **API**: GraphQL with Apollo Server / REST with Express
- **Authentication**: Auth0 / JWT

### Content Storage
- **Database**: PostgreSQL 15 for structured content
- **File Storage**: AWS S3 / MinIO for media assets
- **Search**: Elasticsearch 8 for full-text search
- **Cache**: Redis 7 for content caching

### Publishing & Delivery
- **Static Site Generator**: Next.js SSG / Gatsby
- **CDN**: CloudFront / Cloudflare for global distribution
- **Email**: SendGrid / Mailgun for newsletter delivery
- **Analytics**: Google Analytics 4 / Plausible

### Workflow & Collaboration
- **Version Control**: Git-based content versioning
- **Approval System**: Custom workflow engine
- **Collaboration**: Real-time editing with Yjs / Collaborative editing
- **Localization**: i18next / Crowdin integration

## Key Features

### 1. Unified Content Repository
- Single source of truth for all content types
- Cross-domain content reuse and references
- Centralized asset management
- Content relationships and linking

### 2. Multi-Channel Publishing
```yaml
Channels:
  - Website (Marketing)
  - Documentation Portal
  - Help Center / Knowledge Base
  - Email Newsletters
  - Social Media
  - Mobile Apps (via API)
  - Third-party Integrations
```

### 3. Content Workflow
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: Submit
    InReview --> Draft: Request Changes
    InReview --> Approved: Approve
    Approved --> Scheduled: Schedule
    Approved --> Published: Publish Now
    Scheduled --> Published: Auto-publish
    Published --> Archived: Archive
    Archived --> [*]
```

### 4. Intelligent Search
- Full-text search across all content types
- Faceted search with filters
- Search suggestions and autocomplete
- Content recommendations based on behavior
- Multi-language search support

### 5. Analytics & Insights
- Content performance metrics
- User engagement tracking
- A/B testing for content variants
- SEO optimization suggestions
- Content gap analysis

## API Contracts

### Content Query API

```graphql
# Query marketing content
query GetMarketingContent($type: ContentType!) {
  content {
    marketing(type: $type) {
      id
      title
      body
      publishedAt
      assets {
        url
        type
        alt
      }
      tags
      category
    }
  }
}

# Query product documentation
query GetProductDocs($productId: ID!, $version: String) {
  content {
    productDocs(productId: $productId, version: $version) {
      id
      title
      content
      tableOfContents
      relatedArticles {
        id
        title
      }
      lastUpdated
    }
  }
}

# Query support articles
query GetSupportArticles($query: String, $category: String) {
  content {
    supportArticles(query: $query, category: $category) {
      id
      title
      excerpt
      content
      category
      tags
      helpfulness
      views
    }
  }
}
```

### Content Management API

```graphql
# Create content
mutation CreateContent($input: ContentInput!) {
  createContent(input: $input) {
    id
    status
    createdBy
    createdAt
  }
}

# Update content
mutation UpdateContent($id: ID!, $input: ContentUpdateInput!) {
  updateContent(id: $id, input: $input) {
    id
    version
    status
    updatedAt
  }
}

# Publish content
mutation PublishContent($id: ID!, $channels: [PublishChannel!]!) {
  publishContent(id: $id, channels: $channels) {
    id
    status
    publishedAt
    urls {
      channel
      url
    }
  }
}
```

## Integration Points

### Internal Systems

| System | Integration | Purpose |
|--------|-------------|---------|
| Marketplace | API | Product descriptions, feature lists |
| Support | Embedded | Knowledge base in support tickets |
| Customer Experience | Analytics | Content effectiveness tracking |
| HR | Portal | Internal documentation and training |

### External Services

| Service | Purpose |
|---------|---------|
| Google Analytics | Traffic and engagement metrics |
| SendGrid | Email newsletter delivery |
| Cloudflare | CDN and DDoS protection |
| Algolia | Advanced search functionality |
| Grammarly | Content quality checking |
| Ahrefs | SEO optimization |

## Deployment Strategy

### Development
```bash
docker-compose -f docker-compose.dev.yml up
# Services:
# - CMS: http://localhost:1337
# - Frontend: http://localhost:3000
# - API: http://localhost:4000
```

### Staging
- Kubernetes deployment on EKS
- Separate namespace per environment
- Preview deployments for PRs
- Automated testing before promotion

### Production
- Multi-region deployment (US, EU, APAC)
- Auto-scaling based on traffic
- Blue-green deployments
- CDN edge caching for static content

## Performance Targets

| Metric | Target | Current |
|--------|--------|---------|
| Page Load Time (p95) | < 1.5s | 1.2s |
| API Response Time | < 200ms | 150ms |
| Cache Hit Rate | > 85% | 89% |
| Content Search | < 100ms | 80ms |
| Asset Delivery (CDN) | < 50ms | 35ms |

## Content Workflow

### Publishing Process

1. **Draft Creation**: Author creates content in CMS
2. **Peer Review**: Content reviewed by team members
3. **Approval**: Manager/editor approves content
4. **Scheduling**: Content scheduled for publication
5. **Publication**: Content published to target channels
6. **Analytics**: Performance tracked and analyzed

### Version Control

```typescript
interface ContentVersion {
  id: string;
  contentId: string;
  version: number;
  author: string;
  changes: ContentDiff;
  createdAt: Date;
  published: boolean;
}

// Rollback to previous version
async function rollbackContent(contentId: string, targetVersion: number) {
  const version = await getContentVersion(contentId, targetVersion);
  await publishContent(contentId, version.content);
}
```

## Getting Started

### Prerequisites
- Node.js 20 LTS
- PostgreSQL 15+
- Redis 7+
- Elasticsearch 8+
- Docker & Docker Compose

### Local Setup

```bash
# Clone repository
git clone https://github.com/dutchiono/content-integrated-system.git
cd content-integrated-system

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your configuration

# Start services
docker-compose up -d

# Run migrations
npm run migrate

# Seed sample content
npm run seed

# Start development server
npm run dev
```

### Creating Your First Content

```bash
# Using CLI
npm run content:create -- \
  --type article \
  --title "Getting Started Guide" \
  --category support

# Using API
curl -X POST http://localhost:4000/api/content \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "type": "article",
    "title": "Getting Started Guide",
    "body": "...",
    "category": "support"
  }'
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on:
- Content standards
- Code style
- Testing requirements
- Pull request process

## License

MIT License - See [LICENSE](./LICENSE)

## Support

- Documentation: [docs.ionoi.io/content](https://docs.ionoi.io/content)
- Issues: [GitHub Issues](https://github.com/dutchiono/content-integrated-system/issues)
- Email: content@ionoi.io

---

Historical design note, not deployed product documentation. Original [content-integrated-system/README.md](https://github.com/dutchiono/content-integrated-system/blob/07d1aaa90f1a121c136f19a5131c6008495b465a/README.md).
