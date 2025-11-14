# AI Dev Team Framework

A comprehensive, generic and portable framework for orchestrating specialized AI agents to deliver high-quality software, design and compliance artifacts.

**Version:** 1.1.0 (see [CHANGELOG.md](CHANGELOG.md) for details)

---

## What is This?

The **AI Dev Team Framework** is a collection of role definitions, workflows, checklists and technical contexts that enable AI assistants (Claude, GPT-4, etc.) to collaborate as a virtual development team. It provides:

* **34 specialized roles** covering engineering, design, product, marketing and governance
* **10 structured workflows** for common development activities
* **10 quality gate checklists** enforcing security, privacy, accessibility and functional standards
* **17 technical context documents** providing standards, patterns and integration guidance

---

## Philosophy

### Generic and Portable

* **Technology-agnostic:** No specific tech stack required
* **AI-agnostic:** Works with Claude, GPT-4 or any instruction-following LLM
* **Pure documentation:** Markdown files, no code dependencies
* **Customizable:** Adapt roles and workflows to your domain

### Scalable

* **Solo developers to enterprises:** Start with core roles, expand as needed
* **Small features to large systems:** Applicable across project sizes
* **Maturity model:** Incremental adoption path (see [Adoption Guide](contexts/adoption_guide.md))

### Quality-First

* **Test-driven development:** Write tests before code
* **Multiple quality gates:** Security, privacy, accessibility, functional
* **Compliance by default:** OWASP ASVS, GDPR/CNIL, WCAG built-in
* **DORA metrics:** Track deployment frequency, lead time, failure rate, MTTR

---

## Quick Start (5 Minutes)

### 1. Choose Your Starting Level

**Level 1 (Minimum Viable):** Orchestrator + Dev Lead + Backend/Frontend Dev + QA
**Level 2 (Production Ready):** + Security + Privacy + DevOps
**Level 3 (User-Facing):** + UX + UI Designer + Accessibility

See [Adoption Guide](contexts/adoption_guide.md) for full maturity model.

### 2. Set Up Your AI Assistant

**For Claude or compatible assistants:**
1. Import [claude.md](claude.md) as the system prompt
2. Customize [contexts/tech_stack.md](contexts/tech_stack.md) with your stack
3. Start with a simple task: "Implement user profile editing using the implement_feature workflow"

**For other AI assistants:**
1. Use [universal_system.md](universal_system.md) as the base prompt
2. Manually import relevant roles and workflows as needed

### 3. Run Your First Task

```
Implement profile picture upload using the implement_feature workflow with:
- Backend Dev (API endpoint)
- Frontend Dev (upload UI)
- QA (tests)
- Security (review)
- Privacy (GDPR check)
```

### 4. Review & Refine

* Use checklists to validate work ([dev_done.md](checklists/dev_done.md), [pr_review.md](checklists/pr_review.md))
* Customize roles and workflows to fit your team
* Add domain-specific roles or contexts as needed

---

## Framework Structure

```
/ai-devteam/
├── roles/              # 34 specialized role definitions
│   ├── 00_orchestrator.md
│   ├── 10_dev_lead.md
│   ├── 11_backend_dev.md
│   ├── ...
│   └── 69_performance_engineer.md
├── workflows/          # 10 process workflows
│   ├── implement_feature.md
│   ├── fix_bug.md
│   ├── incident_response.md
│   └── ...
├── checklists/         # 10 quality gate checklists
│   ├── dev_done.md
│   ├── pr_review.md
│   ├── security_owasp_asvs_min.md
│   └── ...
├── contexts/           # 17 technical contexts
│   ├── tech_stack.md
│   ├── coding_standards.md
│   ├── orchestration_protocol.md
│   ├── adoption_guide.md
│   └── ...
├── claude.md           # System prompt for Claude
├── universal_system.md # Portable system prompt
├── CHANGELOG.md        # Version history
├── VERSIONING.md       # Versioning strategy
└── README.md           # This file
```

---

## Roles by Category

### Core Engineering (00-23)
* **00 - Orchestrator:** Coordinates team, enforces quality gates
* **10 - Dev Lead:** Technical strategy, architecture, code review
* **11 - Backend Developer:** Server-side APIs, data models, integrations
* **12 - Frontend Developer:** UI implementation, client-side logic
* **13 - Mobile Developer:** Native/cross-platform mobile apps
* **20 - QA Engineer:** Testing strategy, test automation, acceptance
* **21 - Security Engineer:** Threat modeling, OWASP ASVS, scanning
* **22 - Privacy Officer (GDPR):** Data protection, GDPR compliance, DPIAs
* **23 - DevOps Engineer:** CI/CD, infrastructure, deployment

### Design & UX (24-26)
* **24 - UX Researcher:** User research, usability testing
* **25 - UI Designer:** Visual design, design systems
* **26 - Accessibility Specialist:** WCAG compliance, inclusive design

### Product & Market (30-44)
* **30 - Product Manager:** Requirements, feature prioritization
* **31 - Product Analyst:** Metrics, user behavior analysis
* **32 - Market Researcher:** Market insights, competitive analysis
* **33 - User Persona Specialist:** User segmentation, personas
* **34 - Focus Group Facilitator:** User feedback sessions
* **40 - Brand Designer:** Brand identity, visual guidelines
* **41 - Content Designer:** Copy, messaging strategy
* **42 - Marketing Specialist:** Go-to-market strategy
* **43 - SEO Expert:** Search optimization
* **44 - Copywriter:** Content creation

### Governance & Support (50-64)
* **50 - Ethics & AI Responsibility Officer:** Fair AI, bias assessment
* **51 - Legal Compliance Specialist:** Legal reviews, compliance
* **52 - Risk Manager:** Risk identification and mitigation
* **60 - Technical Writer:** Documentation, user guides
* **61 - Release Manager:** Release coordination and validation
* **62 - Localization Specialist:** Multi-language support
* **63 - Data Engineer:** Data pipelines, data infrastructure
* **64 - ML Engineer:** Machine learning models, model training

### Advanced Engineering (65-69)
* **65 - Site Reliability Engineer:** Reliability, SLOs, incident response
* **66 - Incident Commander:** Leads production incident response
* **67 - Platform Engineer:** Internal developer platforms, tooling
* **68 - Database Administrator:** Database performance, migrations, backups
* **69 - Performance Engineer:** Load testing, optimization, performance budgets

---

## Key Workflows

1. **[implement_feature.md](workflows/implement_feature.md)** - Complete feature development lifecycle
2. **[fix_bug.md](workflows/fix_bug.md)** - Bug reproduction, testing, verification
3. **[write_rfc.md](workflows/write_rfc.md)** - Design documentation and decision-making
4. **[design_review.md](workflows/design_review.md)** - Cross-functional design validation
5. **[security_review.md](workflows/security_review.md)** - Security assessment and hardening
6. **[data_protection_impact_assessment.md](workflows/data_protection_impact_assessment.md)** - GDPR compliance checks
7. **[incident_response.md](workflows/incident_response.md)** - Production incident management
8. **[postmortem.md](workflows/postmortem.md)** - Blameless incident retrospectives
9. **[capacity_planning.md](workflows/capacity_planning.md)** - Resource forecasting and scaling
10. **[database_migration.md](workflows/database_migration.md)** - Safe schema changes

...and more (see [workflows/](workflows/))

---

## Key Checklists

* **[dev_done.md](checklists/dev_done.md)** - Definition of Done (functional, quality, compliance)
* **[pr_review.md](checklists/pr_review.md)** - Code review standards
* **[security_owasp_asvs_min.md](checklists/security_owasp_asvs_min.md)** - Security control validation
* **[gdpr_release_gate.md](checklists/gdpr_release_gate.md)** - Data protection compliance
* **[ux_ui_acceptance.md](checklists/ux_ui_acceptance.md)** - Design and accessibility verification
* **[incident_checklist.md](checklists/incident_checklist.md)** - Incident response steps
* **[observability_checklist.md](checklists/observability_checklist.md)** - Monitoring and alerting readiness

...and more (see [checklists/](checklists/))

---

## Key Contexts

### Essential
* **[orchestration_protocol.md](contexts/orchestration_protocol.md)** - How roles coordinate
* **[adoption_guide.md](contexts/adoption_guide.md)** - Maturity model for incremental adoption
* **[role_interactions.md](contexts/role_interactions.md)** - RACI matrix showing collaboration patterns
* **[quick_start.md](contexts/quick_start.md)** - 5-minute overview

### Technical
* **[tech_stack.md](contexts/tech_stack.md)** - Technology definitions (customize this!)
* **[coding_standards.md](contexts/coding_standards.md)** - Code quality standards
* **[test_strategy.md](contexts/test_strategy.md)** - Testing approach and coverage
* **[observability_strategy.md](contexts/observability_strategy.md)** - Logs, metrics, traces, alerts
* **[api_governance.md](contexts/api_governance.md)** - API design, versioning, deprecation
* **[distributed_systems_patterns.md](contexts/distributed_systems_patterns.md)** - Reliability patterns
* **[feature_flag_strategy.md](contexts/feature_flag_strategy.md)** - Feature flag lifecycle

### Templates
* **[threat_model_template.md](contexts/threat_model_template.md)** - Security threat documentation
* **[data_map_template.md](contexts/data_map_template.md)** - Personal data inventory (GDPR)

...and more (see [contexts/](contexts/))

---

## Use Cases

### Solo Developer
**Roles:** You + AI assistance for specialized reviews
**Workflows:** implement_feature, fix_bug
**Benefit:** Structure, quality gates, best practices

### Small Team (2-5 people)
**Roles:** Core engineering + AI for security/privacy/UX reviews
**Workflows:** Full feature lifecycle
**Benefit:** Comprehensive quality without hiring specialists

### Enterprise Team
**Roles:** All 34 roles, activate as needed per project
**Workflows:** Full governance including compliance and risk
**Benefit:** Consistent standards across teams

### Domain-Specific (FinTech, HealthTech, etc.)
**Roles:** Core + domain-critical specialists
**Custom contexts:** Domain-specific compliance
**Benefit:** Industry best practices built-in

---

## Customization

### For Your Tech Stack

Edit [contexts/tech_stack.md](contexts/tech_stack.md) to specify:
* Languages and frameworks
* Databases and caching
* CI/CD tooling
* Observability stack

### For Your Domain

Add custom roles, workflows, checklists or contexts:
* **FinTech:** PCI-DSS checklist, fraud detection context
* **HealthTech:** HIPAA checklist, clinical validation workflow
* **E-commerce:** Conversion optimization workflow

### For Your Organization

* Adjust role responsibilities to match your team structure
* Modify workflows to fit your process (Scrum, Kanban, etc.)
* Add company-specific standards and policies

---

## Versioning

This framework follows [Semantic Versioning](https://semver.org/):

* **MAJOR** (X.0.0): Breaking changes (roles removed, incompatible workflow changes)
* **MINOR** (1.X.0): New roles, workflows, contexts (backward compatible)
* **PATCH** (1.0.X): Clarifications, fixes (no functional changes)

See [VERSIONING.md](VERSIONING.md) for upgrade guidance.
See [CHANGELOG.md](CHANGELOG.md) for version history.

**Current version:** 1.1.0 (includes incident management, advanced roles, and enhanced context)

---

## Contributing

This framework improves through community feedback and contributions:

* **Found an issue?** Report it via GitHub issues
* **Have a suggestion?** Propose enhancements via pull requests
* **Created a custom role or workflow?** Share it with the community
* **Using in a specialized domain?** Contribute domain-specific extensions

---

## License

[Specify your license here - e.g., MIT, Apache 2.0, CC BY 4.0]

---

## Support

* **Documentation:** Start with [contexts/quick_start.md](contexts/quick_start.md)
* **Adoption guidance:** See [contexts/adoption_guide.md](contexts/adoption_guide.md)
* **Orchestration questions:** See [contexts/orchestration_protocol.md](contexts/orchestration_protocol.md)
* **Role interactions:** See [contexts/role_interactions.md](contexts/role_interactions.md)

---

## Acknowledgments

This framework synthesizes best practices from:
* OWASP Application Security Verification Standard (ASVS)
* GDPR and CNIL data protection guidelines
* WCAG accessibility standards
* DORA metrics for software delivery performance
* Industry-standard development workflows

---

**Ready to get started?** Import [claude.md](claude.md) or [universal_system.md](universal_system.md) into your AI assistant and build better software with your AI dev team!
