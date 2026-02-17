### Product Requirements Document (PRD) for Elevare

#### 1. Product Overview
Elevare, developed under Dimroid Technologies Ltd, is an agentic AI-powered platform known as "The Lie Detector for Code." It verifies developer authenticity through multi-layer code analysis and dynamic viva interrogation while providing interactive teaching from users' own codebases. This addresses portfolio inflation in the tech ecosystem, where vibe coders or unverified devs lead to poor hires. The platform uses Django for a secure backend and React for a responsive frontend, enabling HR teams and companies to scan GitHub repos for specific projects (e.g., an e-commerce app), confirm if it's genuinely developed and verified, and hire based on proven skills—reducing mismatches and project failures.

**Key Differentiators:**
- Combines verification with personalized teaching, turning unverified code into mastered, credible portfolios.
- Agentic AI autonomy for efficient, scalable workflows.
- Focus on practical benefits for companies: Direct GitHub scans reveal if a candidate's e-commerce project shows real commits, original architecture, and explained logic, leading to confident hires.

**Mission:** Restore trust in tech hiring by verifying code ownership and teaching deep understanding, empowering developers while enabling companies to hire verified talent efficiently.

**Scope:** MVP launch with core verification and teaching, expandable to enterprise integrations.

#### 2. Target Audience
- **Primary Users:** Developers and freelancers (self-taught vibe coders) seeking verification and skill enhancement to build credible portfolios.
- **Secondary Users:** HR teams, companies, and startups for verifying candidates' GitHub projects (e.g., scanning an e-commerce repo to confirm authenticity before hiring).
- **Buyers (Employers):** Tech firms needing reliable hires; access reports on verified skills.
- **Sellers (Devs/Freelancers):** Verified users showcasing projects; GitHub integration for easy submission.
- **Demographics:** Tech professionals aged 18-35 in urban areas like Lagos, Nigeria; high GitHub usage, focused on career growth.

#### 3. Goals and Objectives
- **Business Goals:** Position Dimroid Technologies as a leader in AI-driven talent verification. Generate revenue through hybrid freemium model (subscriptions + credits). Aim for 7,500 users in Year 1.
- **User Goals:** Developers gain verifiable skills; companies hire confidently by scanning GitHub for specific projects like e-commerce apps, confirming they're original and well-understood.
- **Success Factors:**
  - **User Adoption:** Partnerships with freelance platforms for endorsements; social campaigns on X.
  - **Security and Trust:** Consent-based verifications, AI anti-fraud detection.
  - **Scalability:** Design for high-volume scans; hybrid pricing covers large repo costs.
  - **Monetization Potential:** Flat subs for access; credits for intensive features like deep analysis.
  - **Competitive Edge:** Beyond static tools, offers teaching and company-specific verification (e.g., "This e-commerce project is verified—hire ready").
  - **Metrics for Success:** 20% MoM growth, 80% verification pass rate, reduced bad hires by 30-50%, NPS >7/10.

#### 4. Key Features
Prioritize verification for hiring benefits, with teaching for developer growth.

**Core Features (MVP):**
- **User Authentication:** Sign-up/login via email/GitHub. Role-based access (dev vs. employer).
- **Verification Management:** Submit GitHub URL/folder; agentic AI scans for structure, commits, and viva. Companies request scans on candidate repos (e.g., e-commerce project), get reports on authenticity.
- **Search and Discovery:** Talent pool search by filters (e.g., "Verified e-commerce projects, Senior level"). HR scans specific GitHub repos for hire decisions.
- **Messaging System:** In-app chat for employer-dev negotiations post-verification.
- **Payments and Transactions:** Hybrid model with Paystack; credits for large scans/teaching.
- **Dashboard:** Dev profiles with aggregated levels; employer views with reports (e.g., "This dev's e-commerce project: 85% original, well-explained—hire recommended").
- **Notifications:** Alerts for verification invites, results, or hire opportunities.

**Enhanced Features (Post-MVP):**
- **Tutoring Integration:** Phase-based learning with snippet recreation and code corrections.
- **Ratings and Reviews:** Employer feedback on hires to refine AI.
- **Mobile Optimization:** React for responsive design.
- **Analytics for Employers:** Custom reports on hire success (e.g., verified vs. non-verified outcomes).
- **Admin Tools:** Moderation for disputes via Django panel.

**Non-Functional Requirements:**
- **Performance:** Handle 100k-line repos efficiently; <5s load times.
- **Security:** OAuth for GitHub, encrypted data, consent for scans.

#### 5. User Stories
- As a developer, I want to verify my GitHub e-commerce project so I can showcase credible skills.
- As an HR user, I want to scan a candidate's GitHub for verified projects so I can hire confidently.
- As a freelancer, I want interactive tutoring on my code so I can improve and re-verify.
- As a company, I want reports on viva explanations so I know the dev understands their work.
- As an admin, I want a dashboard to monitor verifications and resolve issues.
- As a user, I want mobile access so I can verify on the go.

#### 6. Technical Requirements
- **Backend:** Django (Python) for APIs, auth, database (PostgreSQL).
- **Frontend:** React for dynamic UI, JavaScript for interactions.
- **Integrations:** GitHub API for cloning; OpenAI/LangGraph for agentic AI (verification/teaching).
- **Deployment:** AWS/Heroku for scalability; Git for control.
- **Testing:** Django tests for backend, Jest for frontend. Beta with 50 users.
- **Data Model:** Users, Verifications, Credentials, Teaching Sessions.

#### 7. Potential Challenges and Mitigations
- **Low Adoption:** Mitigate with freelance platform partnerships and X campaigns.
- **API Costs for Large Repos:** Hybrid credits to cover expenses.
- **Privacy Concerns:** Consent-based scans; data encryption.
- **Competition:** Differentiate with teaching and company hiring focus.
- **Legal:** Comply with data protection; terms for AI accuracy liability.

#### 8. Roadmap and Brainstorming Notes
- **Phase 1 (1-3 months):** MVP with verification and basic teaching. Launch beta.
- **Phase 2 (3-6 months):** Add full tutoring and employer dashboards; integrate credits.
- **Phase 3 (6+ months):** API expansions for marketplaces; blockchain badges.
- **Brainstorming Ideas:** Gamify levels for devs; employer analytics on hire ROI; focus on niche scans (e.g., e-commerce projects); budget ₦500k for initial marketing on X and campus events. Measure via user feedback and verification volume.