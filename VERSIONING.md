# Framework Versioning Strategy

This document describes how the AI Dev Team framework is versioned and how teams should manage upgrades between versions.

## Version Scheme

This framework uses **Semantic Versioning** (SemVer) with the format `MAJOR.MINOR.PATCH`:

### MAJOR Version (X.0.0)

**Incremented when:**
* Roles are removed or significantly restructured
* Workflows are removed or have incompatible changes
* Core concepts change in ways that break existing implementations
* Checklist requirements change in backward‑incompatible ways

**Impact on users:**
* Teams may need to update their customizations
* System prompts may need restructuring
* Migration guide required

**Example changes:**
* Merging Security Engineer and Privacy Officer into a single Compliance role
* Removing entire workflow files
* Changing the orchestration model fundamentally

---

### MINOR Version (1.X.0)

**Incremented when:**
* New roles are added
* New workflows are added
* New checklists or contexts are added
* Existing content is enhanced with additional sections (backward compatible)
* New best practices or anti‑patterns are documented

**Impact on users:**
* Existing implementations continue working
* Teams can adopt new capabilities at their own pace
* No breaking changes

**Example changes:**
* Adding Site Reliability Engineer role
* Adding incident_response workflow
* Expanding role cards with anti‑patterns sections
* Adding new context documents

---

### PATCH Version (1.0.X)

**Incremented when:**
* Typos or grammatical errors are fixed
* Clarifications are added without changing meaning
* Formatting improvements
* Documentation links updated
* Minor wording improvements for clarity

**Impact on users:**
* No functional changes
* Safe to adopt immediately

**Example changes:**
* Fixing typos in role descriptions
* Improving markdown formatting
* Clarifying ambiguous phrasing

---

## Deprecation Policy

When elements of the framework need to be removed or significantly changed:

1. **Mark as deprecated** in a MINOR version release
   * Add a `**DEPRECATED**` notice at the top of the file
   * Explain why it's deprecated and what replaces it
   * Provide migration guidance

2. **Maintain for at least one MINOR version**
   * Deprecated elements remain available and functional
   * Give teams time to migrate

3. **Remove in next MAJOR version**
   * Deprecated elements are removed from the framework
   * Breaking change documented in CHANGELOG

### Example Deprecation Flow

```markdown
## Version 1.5.0 (MINOR)
- Role 25 (UI Designer) marked as deprecated
- Will be merged with Role 26 (Accessibility Specialist) into new "Product Designer" role
- Migration guide provided in /docs/migrations/ui-designer-deprecation.md

## Version 1.6.0 (MINOR)
- Deprecated role 25 still available

## Version 2.0.0 (MAJOR)
- Role 25 removed
- New role 25 "Product Designer" combines UI design and accessibility
```

---

## Upgrading Between Versions

### PATCH Upgrades (1.0.0 → 1.0.1)

**Process:**
1. Review CHANGELOG for fixes and clarifications
2. Replace framework files with new versions
3. No other changes needed

**Effort:** Minimal (< 1 hour)

---

### MINOR Upgrades (1.0.0 → 1.1.0)

**Process:**
1. Review CHANGELOG for new roles, workflows, contexts
2. Decide which new capabilities to adopt
3. Update system prompts (claude.md) to import new files if desired
4. Customize new roles/workflows to your project context
5. Train team on new capabilities

**Effort:** Low to Moderate (1–4 hours, depending on adoption scope)

**Strategy:**
* **Eager adoption:** Import all new files immediately
* **Selective adoption:** Only import new files relevant to your project
* **Staged adoption:** Wait until you need new capabilities, then import

---

### MAJOR Upgrades (1.0.0 → 2.0.0)

**Process:**
1. Read the migration guide for the MAJOR version
2. Review breaking changes in CHANGELOG
3. Identify customizations impacted by breaking changes
4. Update system prompts and custom content to match new structure
5. Test the updated framework with sample tasks
6. Train team on changes

**Effort:** Moderate to High (4–16 hours, depending on customizations)

**Recommendation:** Plan MAJOR upgrades during low‑activity periods (between projects, sprints).

---

## Version Compatibility

### Framework Compatibility

| Framework Version | Compatible AI Assistants |
|-------------------|--------------------------|
| 1.x               | Claude (all versions), GPT‑4, GPT‑4 Turbo, other instruction‑following LLMs |
| 2.x (future)      | TBD based on AI assistant capabilities |

### File Format Compatibility

The framework uses **Markdown (.md)** files, which are:
* Human‑readable and editable in any text editor
* Version‑controllable with Git
* Platform‑independent
* Compatible with all AI assistants that accept text prompts

---

## How to Check Your Version

### If using version control (Git)

Check the most recent version tag:
```bash
git describe --tags
```

Or check CHANGELOG.md to see which features you have.

### If using downloaded files

Check the top of CHANGELOG.md for the latest version included in your files.

---

## Staying Up to Date

### Notification Options

1. **GitHub Watch:** Star and watch the repository for release notifications
2. **Release RSS:** Subscribe to the releases RSS feed
3. **Changelog review:** Periodically check CHANGELOG.md for updates

### Recommended Update Frequency

* **PATCH versions:** Adopt as soon as available (low risk)
* **MINOR versions:** Review quarterly and adopt relevant additions
* **MAJOR versions:** Plan carefully, adopt when breaking changes provide significant value

---

## Customization and Forking

Teams are encouraged to customize the framework for their needs. When customizing:

### Track Your Customizations

Document your changes:
* Keep a `CUSTOMIZATIONS.md` file listing your modifications
* Use version control to track changes to framework files
* Tag your custom versions separately (e.g. `v1.0.0-acme-1`)

### Merging Upstream Updates

When a new framework version is released:
1. Review upstream changes in CHANGELOG
2. Identify conflicts with your customizations
3. Merge non‑conflicting changes
4. Manually reconcile conflicts
5. Test thoroughly
6. Update your customization documentation

### Contributing Back

If your customizations would benefit other teams, consider contributing them upstream:
* New roles for specialized domains (FinTech, HealthTech, etc.)
* Additional workflows for common scenarios
* Improved checklists or anti‑patterns
* Clearer explanations or examples

---

## Version Support Policy

* **Current MAJOR version:** Actively maintained with MINOR and PATCH releases
* **Previous MAJOR version:** Security fixes and critical patches for 6 months after new MAJOR release
* **Older versions:** Community support only, no official updates

---

## Questions or Issues?

* **Documentation unclear?** Open an issue requesting clarification
* **Suggested improvements?** Propose enhancements via pull request
* **Found a bug?** Report via issue tracker with details

The framework is a living document, improved through community feedback and contributions.
