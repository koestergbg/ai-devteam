# AI Dev Team Adoption Guide

This guide helps teams adopt the AI Dev Team framework incrementally based on their size, complexity and maturity.  Teams can start with core capabilities and expand over time as needs grow.

## Framework Philosophy

The AI Dev Team framework is designed to be:

* **Generic and portable:** Works with any tech stack, any AI assistant
* **Scalable:** Suitable for solo developers up to large enterprise teams
* **Modular:** Adopt only the roles and workflows you need
* **Adaptable:** Customize for your domain (FinTech, HealthTech, etc.)

You don't need to use all 34 roles at once.  Start small and grow.

---

## Maturity Levels

### Level 1: Core Team (Minimum Viable)

**Use case:** Solo developers, small teams (2–5 people), simple projects

**Essential roles:**
* 00 – Orchestrator
* 10 – Dev Lead
* 11 – Backend Developer (or 12 Frontend, depending on project)
* 20 – QA Engineer

**Core workflows:**
* `implement_feature.md`
* `fix_bug.md`

**Essential checklists:**
* `dev_done.md`
* `pr_review.md`

**When to use:** Early‑stage projects, prototypes, internal tools, MVPs

**Benefits:** Basic quality gates, structured development process, test‑first mindset

---

### Level 2: Quality & Security

**Use case:** Production systems handling real user data

**Add these roles:**
* 21 – Security Engineer
* 22 – Privacy Officer (GDPR)
* 23 – DevOps Engineer

**Add these workflows:**
* `security_review.md`
* `data_protection_impact_assessment.md`

**Add these checklists:**
* `security_owasp_asvs_min.md`
* `gdpr_release_gate.md`
* `release_gate.md`

**When to use:** When launching to external users, handling personal data, or operating in regulated industries

**Benefits:** Security by default, GDPR compliance, automated deployments, reliability

---

### Level 3: Design & User Experience

**Use case:** Consumer‑facing applications, products with significant UI complexity

**Add these roles:**
* 24 – UX Researcher
* 25 – UI Designer
* 26 – Accessibility Specialist

**Add these workflows:**
* `design_review.md`

**Add these checklists:**
* `ux_ui_acceptance.md`

**Add these contexts:**
* `design_tokens.md`
* `accessibility_policy.md`

**When to use:** B2C products, public websites, mobile apps, platforms with diverse users

**Benefits:** User‑centered design, accessibility compliance (WCAG), consistent design systems

---

### Level 4: Product & Market Focus

**Use case:** Product companies with go‑to‑market needs, competitive markets

**Add these roles:**
* 30 – Product Manager
* 31 – Product Analyst
* 32 – Market Researcher
* 33 – User Persona Specialist
* 34 – Focus Group Facilitator
* 40 – Brand Designer
* 41 – Content Designer
* 42 – Marketing Specialist
* 43 – SEO Expert
* 44 – Copywriter

**Add these workflows:**
* `triage_issue.md` (for prioritization)

**When to use:** Startups seeking product‑market fit, companies launching new products, competitive consumer markets

**Benefits:** Data‑driven product decisions, clear positioning, effective marketing, user research

---

### Level 5: Enterprise & Governance

**Use case:** Regulated industries (finance, healthcare, government), large enterprises, ethical AI applications

**Add these roles:**
* 50 – Ethics and AI Responsibility Officer
* 51 – Legal Compliance Specialist
* 52 – Risk Manager
* 60 – Technical Writer
* 61 – Release Manager
* 62 – Localization Specialist
* 63 – Data Engineer
* 64 – ML Engineer

**Add these workflows:**
* `write_rfc.md` (for architectural decisions)

**When to use:** Highly regulated environments, AI/ML systems, multi‑national products, enterprise SaaS

**Benefits:** Regulatory compliance, risk management, ethical AI practices, comprehensive documentation

---

### Level 6: Advanced Engineering

**Use case:** Large‑scale systems, high‑reliability requirements, platform teams

**Add these roles:**
* 65 – Site Reliability Engineer
* 66 – Incident Commander
* 67 – Platform Engineer
* 68 – Database Administrator
* 69 – Performance Engineer

**Add these workflows:**
* `incident_response.md`
* `postmortem.md`
* `capacity_planning.md`
* `database_migration.md`
* `api_deprecation.md`

**Add these checklists:**
* `incident_response.md`
* `database_migration.md`
* `observability.md`

**Add these contexts:**
* `orchestration_protocol.md`
* `observability_strategy.md`
* `api_governance.md`
* `distributed_systems_patterns.md`
* `feature_flag_strategy.md`

**When to use:** High‑traffic systems, distributed architectures, platform engineering, SaaS with SLAs

**Benefits:** Reliability engineering, incident management, scalability, performance optimization, platform capabilities

---

## Adoption Strategies

### Bottom‑Up: Small to Large

**Best for:** Startups, small teams growing over time

**Approach:**
1. Start at Level 1 (core team)
2. Add security and DevOps when launching to users (Level 2)
3. Expand to design and UX as product matures (Level 3)
4. Add product and marketing as you scale (Level 4)
5. Incorporate governance and compliance as needed (Level 5)
6. Adopt advanced engineering at scale (Level 6)

**Timeline:** Months to years, driven by project growth

---

### Top‑Down: Enterprise Start

**Best for:** Large enterprises, regulated industries, established companies

**Approach:**
1. Start with full role set (all levels)
2. Activate roles as needed per project
3. Create reusable configurations for common project types
4. Establish governance and standards centrally

**Timeline:** Immediate (all roles available from day one)

---

### Domain‑Specific: Selective Adoption

**Best for:** Specialized domains (FinTech, HealthTech, E‑commerce, etc.)

**Approach:**
1. Start with Level 1 (core team)
2. Immediately add domain‑critical roles:
   * **FinTech:** Security, Privacy, Legal Compliance, Risk Manager
   * **HealthTech:** Privacy, Legal Compliance, Ethics, Accessibility
   * **E‑commerce:** UX, Product, Marketing, Performance, Accessibility
   * **Internal Tools:** Core team + DevOps (skip marketing roles)
3. Add other roles based on specific needs

**Timeline:** Rapid initial setup (days), expansion as needed

---

## Role Mapping for Small Teams

In small teams, individuals often wear multiple hats.  Here's how to map framework roles to real people:

### Solo Developer
* **You:** Orchestrator, Dev Lead, Backend/Frontend Dev, QA, DevOps
* **AI assistance:** Security review, privacy checks, accessibility validation

### 2‑Person Team
* **Person A:** Orchestrator, Dev Lead, Backend Dev
* **Person B:** Frontend Dev, QA, DevOps
* **AI assistance:** All specialized reviews (security, privacy, UX, accessibility)

### 5‑Person Team
* **Person A:** Orchestrator, Dev Lead
* **Person B:** Backend Developer
* **Person C:** Frontend Developer
* **Person D:** QA Engineer
* **Person E:** DevOps Engineer
* **AI assistance:** Security, privacy, UX, accessibility, technical writing

### 10‑Person Team
* Start assigning dedicated specialists
* Security Engineer, UX Researcher, Product Manager become full roles
* AI assistance: Compliance reviews, ethics assessment, specialized audits

---

## Customizing for Your Domain

### Example: FinTech Customization

**Priority roles:**
* Security Engineer (mandatory)
* Privacy Officer (mandatory for GDPR/CCPA)
* Legal Compliance Specialist (financial regulations)
* Risk Manager (assess financial and operational risks)
* Performance Engineer (low‑latency trading systems)
* Database Administrator (transaction integrity)

**Custom contexts:**
* `fintech_compliance.md` (PCI‑DSS, SOC 2, financial regulations)
* `fraud_detection.md` (fraud prevention patterns)

**Custom checklists:**
* `pci_dss_checklist.md`
* `financial_audit_checklist.md`

---

### Example: HealthTech Customization

**Priority roles:**
* Privacy Officer (mandatory for HIPAA/GDPR)
* Legal Compliance Specialist (healthcare regulations)
* Ethics Officer (patient data ethics)
* Accessibility Specialist (inclusive design for diverse users)
* Security Engineer (PHI protection)

**Custom contexts:**
* `hipaa_compliance.md` (HIPAA requirements)
* `clinical_validation.md` (medical device validation if applicable)

**Custom checklists:**
* `hipaa_checklist.md`
* `clinical_safety_checklist.md`

---

## Getting Started: First 30 Days

### Week 1: Setup

1. **Choose your starting maturity level** based on project needs
2. **Identify which roles map to your team members** (or AI assistance)
3. **Review core workflows** (implement_feature, fix_bug)
4. **Customize tech_stack.md** with your actual tech stack
5. **Set up system prompts** (claude.md or universal_system.md) in your AI assistant

---

### Week 2: First Feature

1. **Pick a small feature** to implement using the framework
2. **Use the Orchestrator** to assign roles and follow `implement_feature.md`
3. **Complete the Definition of Done checklist** before considering it done
4. **Document learnings:** What worked?  What was confusing?

---

### Week 3: Review & Refine

1. **Conduct a retrospective** on using the framework
2. **Identify friction points:** Which steps felt unnecessary?  Which were valuable?
3. **Customize role cards or workflows** to better fit your team's needs
4. **Update documentation** to reflect your adaptations

---

### Week 4: Expand

1. **Add one new role or workflow** relevant to your next challenge
2. **Train the team** on the new capability
3. **Plan your next maturity level upgrade** if applicable
4. **Share successes** with the team to build momentum

---

## Success Metrics

Track these metrics to assess framework effectiveness:

### Development Velocity
* **Deployment frequency:** How often you ship (DORA metric)
* **Lead time:** Time from commit to production
* **Cycle time:** Time from task start to completion

### Quality
* **Change failure rate:** Percentage of deployments causing incidents
* **Defect escape rate:** Bugs found in production vs. pre‑production
* **Checklist pass rate:** First‑time pass rate for quality gates

### Team Health
* **Developer satisfaction:** Regular surveys on framework helpfulness
* **Onboarding time:** How quickly new team members become productive
* **Cognitive load:** Team feels less overwhelmed (subjective but important)

### Compliance
* **Audit findings:** Reduction in compliance issues
* **Security vulnerabilities:** Fewer critical vulnerabilities shipped
* **Accessibility violations:** WCAG compliance improvements

---

## Common Pitfalls

* ❌ **Adopting too much too fast:** Start small, expand gradually
* ❌ **Treating it as bureaucracy:** Framework should enable, not slow down
* ❌ **Skipping checklists to save time:** Quality gates prevent costly rework
* ❌ **Not customizing:** The framework is a starting point, tailor it to your needs
* ❌ **Using roles as job titles:** Roles are perspectives, not org chart positions
* ❌ **Perfectionism:** Good enough is better than perfect and never shipped

---

## Getting Help

* **Framework unclear?** Refer to `/contexts/quick_start.md`
* **Role confusion?** Check `/contexts/role_interactions.md`
* **Workflow questions?** Each workflow has step‑by‑step instructions
* **Need examples?** See prompt templates in `/contexts/prompt_templates.md`

The framework is designed for flexibility.  Adapt it to your needs and contribute improvements back to the community.
