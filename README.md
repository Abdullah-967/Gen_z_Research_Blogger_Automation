# Gen Z Research Blogger Automation

An intelligent automation system combining **Airtable as the user interface** and **n8n as the backend engine** to research, analyze, and generate Dutch blog content focused on Generation Z workplace trends for HR and recruitment audiences.

## 🚀 Overview

This system provides a **no-code interface through Airtable** with powerful automation running in the background via n8n. The workflow consists of two main stages:

1. **Research Discovery**: Configure search parameters in Airtable → Click webhook button → n8n finds relevant Gen Z research articles
2. **Content Generation**: Select discovered articles in Airtable → Click webhook button → n8n generates professional Dutch blog posts with AI analysis

**Key Innovation**: Airtable serves as your control dashboard while n8n handles all the complex automation invisibly.

## 📋 System Architecture

### Stage 1: Research Discovery (`scrape_sites __ airtable.json`)
**User Experience**: Configure search in Airtable → Click "Search" button → Results appear in Airtable
**Purpose**: Discovers and catalogues Gen Z workplace research from targeted sources

**Airtable Interface Features**:
- Set search queries, exact terms, date restrictions
- Configure target sites (McKinsey, etc.) and file types
- One-click webhook button to trigger n8n workflow
- Results automatically populate in `scrape_v_all` table

**n8n Backend Process**:
- Google Custom Search API integration
- Intelligent pagination and result filtering  
- Automatic deduplication via Airtable upserts
- Clean data formatting and storage

**Data Pipeline**:
```
Airtable Interface → Webhook Button → n8n Google Search → Results → Airtable Storage
```

### Stage 2: Content Generation (`generate_blogs&linkedin __ airtable.json`)
**User Experience**: Select article in Airtable → Click "Generate Blog" button → Final content appears in Airtable
**Purpose**: Transforms research articles into publication-ready Dutch blog posts

**Airtable Interface Features**:
- Select any discovered article from `scrape_v_all` table
- One-click webhook button to trigger blog generation
- Final content automatically appears in `processed_content` table
- Structured analysis data stored in `analysis_results` table

**n8n Backend Process**:

#### 🔍 Content Processing Pipeline
1. **Web Scraping**: Firecrawl API extracts clean article content and metadata
2. **PDF Processing**: Downloads and processes PDF research documents  
3. **Vector Storage**: Supabase integration for RAG (Retrieval-Augmented Generation)

#### 🤖 AI Agents
- **Blog Maker Agent**: Converts research into professional Dutch blog posts (400-600 words)
- **Sentiment Analyzer Agent**: Extracts themes and sentiment analysis for HR insights
- **AI Chatbot**: Interactive Q&A system powered by stored research data

#### 📊 Multi-Platform Distribution
- **Airtable Storage**: Structured data across multiple tables for easy access
- **Telegram Notifications**: Real-time content delivery notifications
- **LinkedIn/WordPress**: Export-ready content for social media and website publishing

**Data Pipeline**:
```
Airtable Article Selection → Webhook Button → n8n AI Processing → Results → Airtable Tables
```

## 🗄️ Database Schema

### Airtable Base: `Gen_z_Research_Blogger` (your-airtable-base-id)
*Your complete no-code interface for the automation system*

#### Interface Table 1: Search Configuration & Results
**Table**: `scrape_v_all` (your-table-id)
**Purpose**: Configure search parameters and view discovered articles

**User Interface Fields**:
- `scrape_url` (Text) - Article URL (populated by n8n)
- `site` (Text) - Source domain 
- `title` (Text) - Article title (populated by n8n)
- `snippet` (Text) - Preview text (populated by n8n)
- `status` (Select) - Processing status: new/posted/failed
- `index_in_page` (Number) - Search result position
- **🔘 Search Button** - Webhook button to trigger research discovery
- **🔘 Generate Blog Button** - Webhook button to trigger content creation

#### Analysis Table 2: Structured Intelligence
**Table**: `analysis_results` (your-table-id)
**Purpose**: Detailed sentiment and thematic analysis (auto-populated by n8n)

- `theme_id` (Text) - Unique theme identifier
- `source_title` (Text) - Original article title
- `theme_name` (Text) - Identified theme (e.g., "work flexibility", "career development")
- `theme_sentiment` (Text) - Sentiment: positive/neutral/critical from HR perspective
- `theme_justification` (Long Text) - Evidence-based reasoning
- `theme_evidence` (JSON) - Supporting quotes and citations
- `key_insights` (JSON) - Actionable insights for employers
- `bullets_for_blog` (JSON) - Ready-to-use content bullets

#### Content Table 3: Publication-Ready Output
**Table**: `processed_content` (your-table-id)  
**Purpose**: Final publishable content (auto-populated by n8n)

- `blog_text` (Long Text) - Complete Dutch blog post in Markdown
- `linkedin_post` (Text) - Social media version
- `seo_title` (Text) - SEO-optimized title
- `seo_meta` (Text) - Meta description ≤160 characters
- `tags` (Text) - Content tags for categorization
- `author` (Text) - Original research authors
- `slug` (Text) - URL-friendly identifier

## ⚙️ Configuration

### Required API Keys and Credentials
- **Firecrawl API**: `your-api-key`
- **Google Custom Search**: `your-api-key` (Engine: `your-custom-search-engine-id`)
- **OpenAI API**: GPT-4.1-mini for content generation
- **Google Gemini**: For embeddings and chat functionality
- **Airtable OAuth2**: Database operations
- **Supabase**: Vector storage and RAG system
- **Telegram Bot**: Real-time notifications
- **PostgreSQL**: Chat memory storage

### Search Configuration
Default search targets McKinsey & Company research with these parameters:
- **Query**: "Gen Z" labor market
- **Exact Terms**: Gen Z
- **Date Restrictions**: Configurable
- **File Types**: PDF and web articles
- **Language**: Multi-language with Dutch output

## 🎯 Content Generation Rules

### Blog Style Guidelines
- **Language**: Professional Dutch
- **Length**: 400-600 words (hard cap: 650)
- **Tone**: Professional, informative, fact-based
- **Structure**: Title → Introduction → Key Insights → Sentiment Analysis → Conclusion
- **Restrictions**: No emojis, no compound hyphens, avoid subjective language

### SEO Optimization
- Meta descriptions ≤160 characters
- Structured tagging system
- Internal link suggestions
- Social media adaptations

## 📱 How to Use the System

### Step 1: Research Discovery
1. **Open your Airtable base**: Navigate to `Gen_z_Research_Blogger`
2. **Configure search parameters** in the interface fields:
   - Set your search query (default: "Gen Z labor market")
   - Configure exact terms, date restrictions, file types
   - Select target sites (McKinsey, etc.)
3. **Click the Search webhook button** in Airtable
4. **Wait for results**: n8n automatically populates the `scrape_v_all` table with discovered articles

### Step 2: Content Generation  
1. **Review discovered articles** in the `scrape_v_all` table
2. **Select an interesting article** by clicking on its row
3. **Click the Generate Blog webhook button** in Airtable
4. **Monitor progress**: Watch as n8n processes the content
5. **Access your content**: 
   - Final blog post appears in `processed_content` table
   - Detailed analysis appears in `analysis_results` table
   - Telegram notification sent with blog preview

### Webhook Integration Details
The system uses Airtable's native webhook buttons that connect to these n8n endpoints:

**Research Discovery Endpoint**: `/your-webhook-endpoint-path`
**Content Generation Endpoint**: `/your-webhook-endpoint-path`

*Configure your webhook URLs in Airtable buttons to point to your n8n instance endpoints*

## 🤖 AI Agent Capabilities

### Blog Maker Agent
- Converts research into Dutch blog posts
- Maintains professional tone for HR/recruitment audiences
- Includes source citations and SEO metadata
- Generates LinkedIn-ready social posts

### Sentiment Analyzer Agent
- Extracts 3-5 key themes per article
- Labels sentiment as positive/neutral/critical from employer perspective
- Provides evidence-based justifications
- Generates actionable insights for HR professionals

### RAG Chatbot
- Interactive Q&A about stored research
- Context-aware responses using vector similarity
- Persistent chat memory
- Multi-modal document processing

## 🔄 Complete User Workflow

### The No-Code Experience:
1. **🔍 Search Setup**: Configure parameters in Airtable interface
2. **🔘 Click Search**: Webhook button triggers n8n research discovery
3. **📄 Review Results**: Browse discovered articles in Airtable table
4. **🔘 Click Generate**: Webhook button triggers n8n content creation  
5. **📝 Get Content**: Final blogs and analysis appear in Airtable tables
6. **🚀 Publish**: Export content to your preferred platforms

### Behind the Scenes (n8n Automation):
1. **Discovery Phase**: Google search → article extraction → Airtable storage
2. **Content Processing**: Firecrawl scraping → PDF processing → vector storage
3. **AI Analysis**: Parallel blog generation and sentiment analysis
4. **Quality Assurance**: Structured output validation and formatting
5. **Storage & Notification**: Airtable updates + Telegram notifications

## 📊 System Data Flow

```
Airtable Interface → Webhook Buttons → n8n Backend → AI Processing → Results → Airtable Tables
                                           ↓
                                    Vector Database → RAG Chatbot
```

**Key Advantage**: You interact only with Airtable's familiar interface while powerful AI automation runs invisibly in the background.

## 🛠️ Setup Instructions

### 1. API Keys Configuration
Before deploying, replace all placeholder values in the workflow files with your actual credentials:

**Required API Keys:**
- **Firecrawl API**: Replace `your-api-key` with your Firecrawl API key
- **Google Custom Search**: Replace `your-api-key` with your Google API key
- **Google Search Engine ID**: Replace `your-custom-search-engine-id` with your Custom Search Engine ID
- **OpenAI API**: Configure your OpenAI API key in n8n credentials
- **Google Gemini**: Configure your Google API key in n8n credentials
- **Airtable OAuth2**: Set up OAuth2 credentials in n8n
- **Supabase**: Configure your Supabase project URL and API key
- **Telegram Bot**: Replace chat ID with your Telegram chat ID
- **PostgreSQL**: Set up your PostgreSQL connection for chat memory

### 2. Database Configuration
**Airtable Setup:**
- Create your Airtable base and tables
- Replace `your-airtable-base-id` with your actual base ID
- Replace `your-table-id` placeholders with your actual table IDs for:
  - Research results table
  - Analysis results table  
  - Processed content table

### 3. Webhook Configuration
**n8n Setup:**
- Import the workflow files into your n8n instance
- Note the generated webhook URLs from n8n
- Replace `/your-webhook-endpoint-path` with your actual webhook paths
- Configure Airtable buttons to point to your n8n webhook endpoints

### 4. Technical Requirements

**For End Users**:
- Airtable account (your primary interface)
- Access to configured Airtable base with webhook buttons

**For System Administrators**:
- n8n workflow automation platform
- Node.js environment with AI/LangChain capabilities
- Airtable account with OAuth2 setup and webhook configuration
- Supabase database for vector storage
- API subscriptions: OpenAI, Google Custom Search, Firecrawl, Telegram

## 📈 Use Cases & Benefits

**Perfect For**:
- **HR Departments**: Stay current on Gen Z workplace trends without manual research
- **Recruitment Agencies**: Data-driven insights for talent acquisition strategies  
- **Content Marketers**: Automated thought leadership content generation
- **Research Teams**: Systematic analysis of generational workplace studies
- **Business Consultants**: Evidence-based insights for client recommendations

**Key Benefits**:
- **No Technical Skills Required**: Airtable interface requires zero coding
- **Consistent Output**: Professional Dutch content following HR industry standards
- **Time Savings**: Hours of research and writing reduced to button clicks
- **Evidence-Based**: All content backed by legitimate research sources
- **Multi-Format Output**: Blog posts, social media, and structured analysis data

## 🏷️ Tags
- `genz` - Generation Z research focus
- `airtable_v` - Airtable integration version
- `meetup` - Community and networking insights

---

*This automation system streamlines the entire content pipeline from research discovery to publication, enabling HR professionals to stay current with Generation Z workplace trends through data-driven, professionally crafted Dutch content.*