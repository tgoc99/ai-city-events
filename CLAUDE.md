# AI City Events - Personalized Discovery Service

## Project Overview
An AI-powered email service that personalizes city event and activity recommendations for busy urban professionals. The system learns user preferences through feedback and delivers daily personalized recommendations via email.

## Key Technologies
- **Frontend**: Next.js with Vercel deployment
- **Backend**: Node.js/TypeScript serverless functions
- **Database**: Supabase (PostgreSQL)
- **Email Service**: Postgrid (send/receive with webhooks)
- **LLM**: OpenAI API for content generation and web research
- **Hosting**: Vercel for frontend, Supabase Edge Functions for backend
- **Scheduling**: Supabase pg_cron or Inngest

## Architecture
- Monorepo structure (frontend + backend functions)
- Serverless functions for email generation and webhook handling
- LLM-powered daily content research and personalization
- Email-based user interface and feedback loop

## MVP Features
1. **Landing Page Signup**: Email capture with user preferences
2. **Daily Email Generation**: LLM researches and personalizes recommendations
3. **Feedback Ingestion**: Process email replies to improve recommendations
4. **Data Management**: Store user profiles, feedback, and email history

## Development Commands
```bash
# Setup
npm install
npm run dev

# Testing
npm run test
npm run lint
npm run typecheck

# Deployment
npm run build
vercel deploy
```

## Environment Variables
- `OPENAI_API_KEY`: OpenAI API key for LLM operations
- `SUPABASE_URL`: Supabase project URL
- `SUPABASE_ANON_KEY`: Supabase anonymous key
- `POSTGRID_API_KEY`: Postgrid API key for email operations
- `POSTGRID_WEBHOOK_SECRET`: Webhook verification secret

## Key Files & Directories
- `/docs/` - Project documentation and specifications
- `/src/app/` - Next.js frontend application
- `/src/functions/` - Serverless backend functions
- `/src/lib/` - Shared utilities and database operations
- `/src/types/` - TypeScript type definitions

## Current Status
Project initialization phase - setting up repository structure and documentation.