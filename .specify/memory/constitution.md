<!--
Sync Impact Report:
Version: 0.0.0 → 1.0.0
Modified Principles: Initial constitution creation
Added Sections: All sections (initial creation)
Removed Sections: None
Templates Requiring Updates:
  ✅ .specify/templates/plan-template.md - Constitution Check section aligns with principles (no changes needed)
  ✅ .specify/templates/spec-template.md - User scenarios align with test-first methodology (no changes needed)
  ✅ .specify/templates/tasks-template.md - Updated to make tests REQUIRED per Principle I (Test-First Discipline)
    - Changed line 11: Tests now REQUIRED (was OPTIONAL)
    - Changed test section headers: "REQUIRED per Constitution" (was "OPTIONAL - only if tests requested")
    - Updated parallel example comment to reflect tests are always required
Follow-up TODOs: None
-->

# cachyLLM Constitution

## Core Principles

### I. Test-First Discipline (NON-NEGOTIABLE)

All code changes MUST follow Test-Driven Development (TDD) methodology with integration-focused testing.

**Non-negotiable rules:**
- Tests MUST be written before implementation code
- Tests MUST fail before implementation begins (Red-Green-Refactor cycle)
- Integration tests MUST test complete user journeys end-to-end without mocks
- Tests MUST use same import paths as application code (`@/` aliases, not relative paths)
- Element visibility MUST be validated before interaction in tests: `expect(element).toBeVisible()`
- Real data persistence MUST be used in tests (fake-indexeddb for IndexedDB, in-memory databases)
- Browser module resolution MUST be verified by integration tests

**Rationale:** Catches integration problems early, ensures browser module resolution works correctly, prevents "tests pass in Node.js but fail in browser" issues. TDD enforces design thinking before implementation.

### II. Type Safety & Import Discipline

TypeScript usage MUST maintain strict type safety with correct distinction between compile-time and runtime imports.

**Non-negotiable rules:**
- Interfaces MUST use type-only imports: `import type { MyInterface } from './types'`
- Runtime values (classes, functions, objects) MUST use regular imports
- Tests MUST use identical import paths as application code
- Browser module resolution failures MUST be caught by integration tests
- No `any` types except in justified edge cases with inline documentation
- Type assertions MUST be avoided unless necessary with clear justification comments

**Rationale:** TypeScript interfaces are compile-time only and don't exist at runtime. Incorrect interface imports cause "works in tests but fails in browser" issues. Strict typing catches errors early and improves maintainability.

### III. Mobile-First Responsive Design

All UI components MUST be designed mobile-first with progressive enhancement for larger screens.

**Non-negotiable rules:**
- Initial designs MUST target mobile viewport dimensions (320px-480px)
- Touch targets MUST be adequately sized (minimum 44x44px per Apple/Material Design guidelines)
- Desktop layouts MUST enhance rather than redesign mobile patterns
- Testing MUST verify mobile usability before desktop optimization
- Responsive breakpoints MUST follow mobile → tablet → desktop progression
- Touch interactions MUST be the primary interaction model (hover states are enhancements)

**Rationale:** Mobile devices are often the primary use case. Designing mobile-first prevents desktop-centric assumptions and ensures usability on all devices. Progressive enhancement ensures better user experience across the spectrum.

### IV. Privacy-First Architecture

Applications MUST maintain user privacy as a foundational design principle.

**Non-negotiable rules:**
- Data storage MUST default to local-only (browser IndexedDB, local files, device storage)
- External API calls MUST be justified and documented with privacy impact assessment
- User data transmission MUST be minimized and encrypted when necessary
- No analytics or tracking that transmits data externally without explicit user consent
- Authentication systems MUST be privacy-preserving where possible
- Data retention policies MUST be documented and implemented

**Rationale:** Builds user trust and positions applications as privacy-focused alternatives to cloud-based platforms. Privacy-first design prevents accidental data leakage and aligns with modern privacy regulations (GDPR, CCPA).

### V. Simplicity & YAGNI (You Aren't Gonna Need It)

Development MUST prioritize simplicity and avoid premature optimization or over-engineering.

**Non-negotiable rules:**
- Only build features that are explicitly required now
- Avoid abstractions until patterns emerge naturally (Rule of Three)
- No speculative frameworks or architectural patterns "for future flexibility"
- Code MUST be readable and self-documenting before adding comments
- Dependencies MUST be justified - each added library increases maintenance burden
- Complexity MUST be tracked and justified in implementation plans

**Rationale:** Over-engineering creates maintenance burden, slows development, and makes code harder to understand. YAGNI forces focus on actual requirements and prevents wasted effort on unused features.

## Development Workflow

### Test-Driven Development Cycle

1. **Feature Specification**: User story with acceptance scenarios documented in `spec.md`
2. **Test Creation**: Integration tests written first, covering complete user journey
3. **Test Validation**: Verify tests fail appropriately (Red phase)
4. **Implementation**: Write minimal code to make tests pass (Green phase)
5. **Refactoring**: Clean up code while keeping tests green (Refactor phase)
6. **Verification**: Run full test suite including browser-based validation

### Code Review Requirements

All code changes MUST pass review before merging:

- All PRs MUST include passing tests
- Integration tests MUST demonstrate actual browser module resolution works
- UI changes MUST include mobile viewport testing
- New dependencies MUST be justified with rationale
- Complexity additions MUST be documented in Complexity Tracking table
- Privacy violations MUST be rejected immediately
- Type safety violations MUST be rejected

### Commit Standards

- Commits MUST be atomic (one logical change per commit)
- Commit messages MUST follow conventional commits format: `type(scope): description`
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`
- Breaking changes MUST be indicated with `!` or `BREAKING CHANGE:` footer

## Technology Governance

### Technology Stack Approval Process

New libraries, frameworks, or tools MUST be justified with:

1. **Problem Statement**: Specific problem current stack cannot solve
2. **Privacy Impact**: Data transmission risks and privacy implications
3. **Bundle Size**: Impact on application size and load time
4. **Mobile Performance**: Performance impact on mobile devices
5. **Testing Strategy**: How the new dependency will be tested
6. **Maintenance Burden**: Long-term support and update requirements

### Prohibited Patterns

These patterns are prohibited without explicit constitutional amendment:

- Server-side rendering without clear justification (violates privacy-first)
- External API calls that transmit user data without consent
- Analytics or telemetry that transmits data externally
- Mocking in integration tests (use real implementations with test doubles)
- Type assertions without clear justification comments
- `any` types without inline documentation
- Relative imports in production code (use path aliases)

### Design Pattern Consistency

- UI terminology MUST be documented and used consistently
- Visual design patterns MUST be documented and applied uniformly
- Component naming MUST follow established conventions
- State management patterns MUST be consistent across the application
- Error handling patterns MUST be standardized

## Governance

### Amendment Process

Constitutional changes follow this process:

1. **Proposal**: Document proposed change with rationale in PR description or discussion
2. **Impact Analysis**: Assess impact on existing features, templates, and codebase
3. **Template Updates**: Update all affected templates in `.specify/templates/`
4. **Version Increment**: Follow semantic versioning for constitution (MAJOR.MINOR.PATCH)
5. **Approval**: Requires explicit sign-off on constitutional change
6. **Migration**: Update existing specs/plans/code to comply with new principles

### Versioning Policy

Constitution version follows semantic versioning:

- **MAJOR**: Backward incompatible principle removals or redefinitions
- **MINOR**: New principle added or materially expanded guidance section
- **PATCH**: Clarifications, wording fixes, non-semantic refinements

### Compliance Enforcement

- All feature specifications (`spec.md`) MUST align with constitutional principles
- All implementation plans (`plan.md`) MUST include Constitution Check section
- All PRs MUST be reviewed for constitutional compliance
- Complexity additions MUST be justified in plan.md Complexity Tracking table
- Privacy violations MUST be rejected immediately
- Test-first violations MUST be rejected immediately

### Runtime Development Guidance

For day-to-day development decisions and code patterns, projects SHOULD maintain a `CLAUDE.md` or `DEVELOPMENT.md` file providing:

- Detailed import guidelines and examples
- Testing approach with specific patterns
- Project-specific conventions and standards
- UI terminology with usage examples
- Visual design pattern implementations

**Constitution supersedes all other documentation.** In conflicts between constitution and other docs, constitution takes precedence. Runtime guidance files provide implementation details within constitutional constraints.

**Version**: 1.0.0 | **Ratified**: 2026-01-18 | **Last Amended**: 2026-01-18
