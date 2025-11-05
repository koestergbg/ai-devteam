# Changelog

All notable changes to the AI Dev Team framework will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- 5 new universal roles: Site Reliability Engineer (65), Incident Commander (66), Platform Engineer (67), Database Administrator (68), Performance Engineer (69)
- 2 new incident management workflows: incident_response.md, postmortem.md
- Orchestration protocol context document defining agent coordination patterns
- CHANGELOG.md and VERSIONING.md for framework evolution management
- Adoption guide with maturity model for incremental framework adoption
- Role interactions matrix showing collaboration patterns
- 4 new technical context documents: observability_strategy.md, api_governance.md, distributed_systems_patterns.md, feature_flag_strategy.md
- Anti-patterns sections to all role cards
- Context-specific guidance to checklists
- Guidance sections to templates (threat model, data map)
- 4 new specialized checklists: incident_response.md, database_migration.md, api_deprecation.md, observability.md
- 3 additional workflows: capacity_planning.md, database_migration.md, api_deprecation.md
- Enhanced README.md with framework philosophy and overview

### Changed
- Updated claude.md to import all new files

## [1.0.0] - 2025-11-05

### Added
- Initial release with 29 roles across 6 functional domains
- 7 core workflows for common development activities
- 6 quality gate checklists (dev_done, pr_review, release_gate, security, GDPR, UX)
- 13 technical context documents
- Main system prompts (claude.md, universal_system.md)
- Quick start guide for framework adoption
- Role cards covering:
  - Engineering: Orchestrator (00), Dev Lead (10), Backend Dev (11), Frontend Dev (12), Mobile Dev (13), QA Engineer (20), Security Engineer (21), Privacy Officer (22), DevOps Engineer (23)
  - Design & UX: UX Researcher (24), UI Designer (25), Accessibility Specialist (26)
  - Product: Product Manager (30), Product Analyst (31), Market Researcher (32), User Persona Specialist (33), Focus Group Facilitator (34)
  - Marketing: Brand Designer (40), Content Designer (41), Marketing Specialist (42), SEO Expert (43), Copywriter (44)
  - Governance: Ethics Officer (50), Legal Compliance (51), Risk Manager (52), Technical Writer (60), Release Manager (61), Localization Specialist (62), Data Engineer (63), ML Engineer (64)
- Workflows: triage_issue, implement_feature, fix_bug, write_rfc, design_review, security_review, data_protection_impact_assessment
- Contexts: tech_stack, coding_standards, test_strategy, threat_model_template, data_map_template, design_tokens, accessibility_policy, integration_github, integration_ci_cd, integration_scanners, quality_metrics, prompt_templates, quick_start
- Generic, portable framework design applicable to any tech stack
- Support for Claude, GPT-4 and other AI assistants

[Unreleased]: https://github.com/yourusername/ai-devteam/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/yourusername/ai-devteam/releases/tag/v1.0.0
