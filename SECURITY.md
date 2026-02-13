# Security Policy

## ⚠️ Legacy Repository Notice

**This repository is LEGACY/UNMAINTAINED and contains known security vulnerabilities.**

This is a **fork** of a Jenkins CI radiator dashboard project that is no longer actively maintained.

### Known Security Issues

This repository has **30 total alerts** including **2 HIGH** severity vulnerabilities:

**High:**
- **Jenkins Core** - Denial of Service vulnerability in HTTP-based CLI
- Additional Jenkins dependency vulnerabilities

**Medium/Low:**
- Multiple transitive dependency vulnerabilities
- Groovy/Java ecosystem security issues

### Why Can't These Be Fixed?

- Depends on **Jenkins Core** versions with known vulnerabilities
- Would require Jenkins version upgrade and compatibility testing
- Groovy and Java dependencies need major version updates
- Project appears inactive (original fork)
- No active maintenance or security patches

### Context

This is a **forked CI/CD dashboard project** for Jenkins. It is:
- A visualization tool for Jenkins build status
- Originally from https://github.com/xelnaga/radiate
- Requires Jenkins server to function
- Last meaningfully updated several years ago

### Recommendations

**For Users:**
- ❌ **DO NOT** deploy this in production Jenkins environments
- ❌ **DO NOT** expose to internet without security review
- ❌ **DO NOT** use with sensitive CI/CD systems
- ✅ Consider modern alternatives:
  - Jenkins Blue Ocean (built-in modern UI)
  - Jenkins Dashboard plugins (official)
  - Third-party maintained CI dashboards

**For Maintainers:**
- Consider archiving this fork if not actively maintained
- If maintenance is desired, update needed:
  - Upgrade Jenkins dependencies to latest versions
  - Update Groovy and Java toolchain
  - Address all security vulnerabilities
  - Add comprehensive security testing

### Reporting Security Issues

As this is an unmaintained legacy fork, security reports will not be actively addressed. If you need Jenkins radiator functionality:
1. Use official Jenkins plugins and dashboards
2. Explore actively maintained alternatives
3. Fork and modernize with current dependencies

---

**Original Repository:** https://github.com/xelnaga/radiate  
**Status:** LEGACY/UNMAINTAINED FORK  
**Last Updated:** 2026-02-13  
**Vulnerability Count:** 30 total (2 HIGH, multiple MEDIUM/LOW)  
**Type:** Groovy/Java/Jenkins project
