# AI City Events - Project Brief

## Problem Statement

People struggle to discover activities and events that match their interests in their city due to:

- **Information Fragmentation**: Events are scattered across multiple websites, social media platforms, and apps
- **Time Investment**: Manually searching for activities takes significant effort that busy people don't have
- **Generic Recommendations**: Most discovery tools provide the same suggestions to everyone, ignoring personal preferences
- **Lack of Learning**: Existing tools don't improve based on what users actually enjoy
- **Decision Fatigue**: Too many options without personalization leads to paralysis

The current solutions (event apps, social media, email newsletters) fail because they either require active searching or send generic mass emails that don't respect individual preferences.

---

## Proposed Solution

An AI-powered email service that:

1. **Learns User Preferences**: Captures interests during signup and continuously refines understanding through feedback
2. **Automated Daily Discovery**: LLM researches current events/activities across multiple web sources daily
3. **Personalized Recommendations**: Generates unique email content for each user based on their city, age, interests, and past feedback
4. **Feedback Loop**: Users simply reply to emails with thoughts/changes → system learns and improves
5. **Zero Friction**: Email-based interface requires no app downloads or website visits

**Key Differentiators:**
- Truly personalized (not segmented marketing)
- Learns from natural language feedback
- Fresh daily content via LLM web research
- Simple email interface

---

## Target Users

**Primary User Segment: Busy Urban Professionals**
- **Demographics**: Ages 25-45, living in mid-to-large cities
- **Behaviors**: Check email regularly, limited time for activity planning
- **Needs**: Want to explore their city but lack time to research
- **Pain Points**: Feel like they're missing out on local culture/events
- **Goals**: Discover activities that match their interests without effort

**Secondary User Segment: Newcomers to Cities**
- **Demographics**: Recent transplants, any age
- **Behaviors**: Actively seeking to explore and integrate
- **Needs**: Learn what their new city offers quickly
- **Pain Points**: Don't know where to start, overwhelmed by options
- **Goals**: Build social connections and familiarity with their new home

---

## Goals & Success Metrics

**Business Objectives:**
- Launch MVP with 100+ active subscribers across 3+ cities within first month
- Achieve 40%+ email open rate (industry standard is ~20%)
- Maintain 10%+ reply/engagement rate from users providing feedback

**User Success Metrics:**
- Users find at least one activity per week they want to attend
- 60%+ of users provide feedback at least once per month
- Users report feeling more connected to their city (measured via optional feedback)

**Key Performance Indicators:**
- Daily active email recipients
- Reply rate (feedback provided)
- Email open rate
- Unsubscribe rate (target: <2%)
- Quality of LLM recommendations (measured by positive feedback ratio)

---

## MVP Scope

**Core Features (Must Have):**

1. **Landing Page Signup**
   - Single-page site with email capture form
   - Fields: Name, Email, City (dropdown), Age (optional), Interests (free-form text)
   - Email verification
   - Success confirmation

2. **Daily Email Generation**
   - Scheduled daily job triggers LLM recommendation generation
   - LLM researches web sources for current events/activities in user's city
   - Personalized email content based on user profile + past feedback
   - Send via Postgrid

3. **Feedback Ingestion**
   - Receive reply emails via Postgrid webhook
   - Parse and store feedback in database
   - Send automated acknowledgment email
   - Associate feedback with user profile

4. **Data Management**
   - Store user profiles (Supabase)
   - Store feedback history
   - Store email send history

**Out of Scope for MVP:**
- Admin dashboard
- Email frequency customization (daily only)
- Manual event curation
- User authentication/login
- Email unsubscribe tracking (use Postgrid's built-in)
- Multiple emails per day
- Social features
- Mobile app

---

## Post-MVP Vision

**Phase 2 Features:**
- Admin dashboard for monitoring
- User preference updates via email commands
- Weekly digest option
- Email template customization
- Analytics on recommendation quality

**Long-term Vision:**
- Partnership with event organizers
- Monetization through sponsored recommendations (clearly marked)
- Expansion to 50+ cities
- API for third-party integrations

---

## Technical Considerations

**Platform Requirements:**
- Web-based landing page (responsive)
- Email processing (send/receive)
- Scheduled job execution (daily)
- Database storage

**Technology Preferences:**
- **Frontend**: Simple static site (Next.js, Vercel deployment)
- **Backend**: Node.js/TypeScript serverless functions
- **Database**: Supabase (PostgreSQL)
- **Email Service**: Postgrid (send/receive with webhooks)
- **LLM**: OpenAI API
- **Hosting**: Vercel for frontend, Supabase Edge Functions or similar for backend
- **Scheduling**: Supabase pg_cron or Inngest

**Architecture Considerations:**
- **Repository Structure**: Monorepo (frontend + backend functions)
- **Service Architecture**: Serverless functions for email generation and webhook handling
- **Testing Requirements**: Unit tests for LLM prompt engineering, integration tests for email flow

---

## Constraints & Assumptions

**Constraints:**
- **Budget**: Aim for free-tier limits where possible (Vercel, Supabase free tiers)
- **Timeline**: MVP in 4-6 weeks
- **Resources**: Solo developer initially
- **Technical**: Must use Postgrid, Supabase, OpenAI as specified

**Key Assumptions:**
- Users will provide meaningful feedback via email replies
- LLM can effectively research and curate city events from web sources
- Daily email cadence won't lead to high unsubscribe rates
- Postgrid webhook reliability is sufficient
- OpenAI API costs will remain manageable at scale

---

## Risks & Open Questions

**Key Risks:**
- **LLM web research quality**: Can OpenAI reliably find current, accurate event information?
- **Email deliverability**: Will emails land in inbox or spam?
- **Cost scaling**: OpenAI API costs may spike with user growth
- **Feedback parsing**: Will users provide structured enough feedback for the LLM to learn?
- **Cold start problem**: How to provide good recommendations for new users with minimal data?

**Open Questions:**
- What's the fallback if LLM can't find events for a specific city on a given day?
- How do we handle users who never provide feedback?
- Should we set a minimum city size threshold?
- What's the plan for handling inappropriate user feedback?

**Areas Needing Further Research:**
- Postgrid pricing at scale
- OpenAI rate limits and costs for web browsing/research
- Best practices for LLM-based web research
- Email deliverability optimization techniques

---

## Next Steps

**Immediate Actions:**
1. Finalize technology stack details
2. Create comprehensive PRD with epic/story structure
3. Design system architecture (data models, API flows, LLM prompts)
4. Set up development environment

**PM Handoff:**

This Project Brief provides the full context for the personalized city events email service. Please start in 'PRD Generation Mode', review the brief thoroughly to work with the user to create the PRD section by section as the template indicates, asking for any necessary clarification or suggesting improvements.

---

**Project Brief Complete!**