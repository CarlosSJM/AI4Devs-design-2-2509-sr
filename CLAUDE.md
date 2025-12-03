# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a documentation repository for a master's program exercise focused on creating product documentation and diagrams for an ATS (Applicant Tracking System) called **LTI**. The repository is part of module 4 of the AI4Devs-design course.

## Project Context

### Exercise Objectives
1. Act as a Product Manager and Business Analyst
2. Generate User Stories (minimum 2) with best practices
3. Build a Product Backlog with prioritized User Stories
4. Select a User Story and create technical work tickets
5. (Bonus) Estimate effort using Fibonacci, Planning Poker, or T-shirt sizes

### Repository Structure
```
/
├── LTI-CSM/
│   └── LTI-CSM-MVP.md    # Product requirements and MVP specification
└── ReadMe.md             # Exercise instructions (bilingual)
```

## LTI Project Details

### Product Vision
LTI is a modern ATS that prioritizes simplicity and collaboration, targeting startups and SMBs (10-200 employees) that hire 2-20 people per year.

### Core Features (MVP)
1. **Job Management** - Create, edit, and publish job postings
2. **Career Page** - Public page at `company.lti-ats.com/jobs`
3. **Candidate Pipeline** - Kanban board with drag-and-drop
4. **Interview Scheduling** - Google Calendar integration
5. **Team Collaboration** - Comments, @mentions, notifications

### Technical Stack (Proposed)
- **Frontend**: Next.js 14 (App Router)
- **UI**: Tailwind + shadcn/ui
- **Database**: Supabase (PostgreSQL)
- **ORM**: Prisma
- **Auth**: Supabase Auth
- **Storage**: Cloudflare R2
- **Email**: Resend
- **Calendar**: Google Calendar API
- **Hosting**: Vercel

### Data Model
The system includes entities for:
- Company, User, Job, Stage
- Candidate, Application
- Comment, Interview, Activity

## Development Commands

As this is currently a documentation-only repository, there are no build or test commands. When implementing the LTI system based on these specifications, typical commands would include:

```bash
# For a Next.js implementation:
npm install          # Install dependencies
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run tests
npm run lint         # Run linting
npx prisma migrate   # Run database migrations
```

## Working with This Repository

### Current Tasks
1. Create User Stories based on the MVP specification
2. Prioritize stories in a Product Backlog
3. Break down stories into technical tickets
4. Document everything in markdown format

### File Naming Convention
- User Stories: `UserStories-[initials].md`
- Prompts used: `prompts.md`
- Place files in folder: `LTI-[initials]/`

### Git Workflow
1. Update to latest version before making changes
2. Create your `LTI-[initials]/` folder
3. Add your documentation files
4. Submit pull request

## Key Considerations

### When Creating User Stories
- Follow the template provided in the exercise
- Include acceptance criteria
- Consider both functional and non-functional requirements
- Focus on MVP features first

### When Prioritizing
- Consider business value
- Technical dependencies
- User impact
- Implementation complexity

### Technical Tickets Should Include
- Clear description
- Implementation details
- Dependencies
- Acceptance criteria
- Effort estimation