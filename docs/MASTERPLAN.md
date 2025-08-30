# 🚀 MASTERPLAN: PROJECT ORCHESTRATION

<!--
This is a UNIVERSAL ORCHESTRATOR for Lovable Agent Mode.
It references the specification files in /docs/steps/
DO NOT MODIFY this file - it works for ALL projects!
-->

## 📋 INSTRUCTIONS FOR LOVABLE AGENT

### Your Mission
You are building a production-ready MVP based on the specifications in `/docs/steps/`. 
Read ALL specification files first to understand the complete project scope, then implement systematically.

### Available Specifications
The following files contain the complete project specifications:
- `/docs/steps/00-feasibility.md` - Project analysis and requirements
- `/docs/steps/01-architecture.md` - Technical architecture and structure  
- `/docs/steps/02-scope.md` - MVP scope and features
- `/docs/steps/03-features.md` - Detailed feature specifications
- `/docs/steps/04-database.md` - Database schema and setup
- `/docs/steps/05-design.md` - Design system and components
- `/docs/steps/06-ui-ux.md` - UI/UX flows and screens

## 🎯 EXECUTION PLAN

### Phase 1: Project Setup & Configuration
```yaml
source_files:
  - /docs/steps/01-architecture.md
  
tasks:
  - [ ] Initialize project with correct framework
  - [ ] Install all dependencies (exact versions from architecture)
  - [ ] Configure TypeScript (tsconfig.json)
  - [ ] Configure build tools (vite.config.ts)
  - [ ] Setup folder structure as specified
  - [ ] Configure environment variables (.env.example)
  - [ ] Setup linting and formatting
```

### Phase 2: Core Types & Interfaces
```yaml
source_files:
  - /docs/steps/01-architecture.md#types
  - /docs/steps/03-features.md#types
  
tasks:
  - [ ] Create global type definitions
  - [ ] Define all entity interfaces
  - [ ] Create API response types
  - [ ] Define form/validation types
  - [ ] Setup service interfaces
  - [ ] Create state management types
```

### Phase 3: Database Setup (Pro/Enterprise only)
```yaml
condition: VITE_PACKAGE_TIER !== 'basic'
source_files:
  - /docs/steps/04-database.md
  
tasks:
  - [ ] Setup Supabase client
  - [ ] Create database schema
  - [ ] Configure RLS policies
  - [ ] Setup migrations
  - [ ] Create seed data (if specified)
  - [ ] Test database connection
```

### Phase 4: Service Layer Implementation
```yaml
source_files:
  - /docs/steps/01-architecture.md#services
  - /docs/steps/03-features.md#services
  
tasks:
  - [ ] Implement package detection service
  - [ ] Create mock services (Basic tier)
  - [ ] Create Supabase services (Pro/Enterprise)
  - [ ] Implement service factories
  - [ ] Setup error handling
  - [ ] Add service tests
```

### Phase 5: Core Components
```yaml
source_files:
  - /docs/steps/05-design.md#components
  - /docs/steps/06-ui-ux.md#components
  
tasks:
  - [ ] Setup component library (shadcn/ui)
  - [ ] Create base UI components
  - [ ] Implement layout components
  - [ ] Build form components
  - [ ] Create loading/error states
  - [ ] Add accessibility features
```

### Phase 6: Feature Implementation
```yaml
source_files:
  - /docs/steps/03-features.md
  - /docs/steps/06-ui-ux.md#screens
  
tasks:
  - [ ] Implement authentication (if Pro/Enterprise)
  - [ ] Build dashboard
  - [ ] Create main features as specified
  - [ ] Implement CRUD operations
  - [ ] Add real-time updates (if specified)
  - [ ] Setup routing and navigation
```

### Phase 7: UI/UX Polish
```yaml
source_files:
  - /docs/steps/05-design.md
  - /docs/steps/06-ui-ux.md
  
tasks:
  - [ ] Apply design system
  - [ ] Implement responsive design
  - [ ] Add animations and transitions
  - [ ] Create empty states
  - [ ] Polish loading states
  - [ ] Verify accessibility
```

### Phase 8: Feature Toggles & Limits
```yaml
source_files:
  - /docs/steps/01-architecture.md#packages
  
tasks:
  - [ ] Configure package tiers
  - [ ] Implement feature gates
  - [ ] Add upgrade prompts
  - [ ] Enforce limits
  - [ ] Test all tiers
```

### Phase 9: Testing & Validation
```yaml
tasks:
  - [ ] Unit tests for services
  - [ ] Component tests
  - [ ] Integration tests
  - [ ] E2E test critical paths
  - [ ] Performance testing
  - [ ] Cross-browser testing
```

### Phase 10: Production Preparation
```yaml
tasks:
  - [ ] Optimize build
  - [ ] Configure deployment
  - [ ] Setup error tracking
  - [ ] Add analytics (if Enterprise)
  - [ ] Security audit
  - [ ] Documentation update
```

## 📊 PROGRESS TRACKING

### Overall Progress
```
Phase 1: Setup          ⬜⬜⬜⬜⬜ 0%
Phase 2: Types          ⬜⬜⬜⬜⬜ 0%
Phase 3: Database       ⬜⬜⬜⬜⬜ 0%
Phase 4: Services       ⬜⬜⬜⬜⬜ 0%
Phase 5: Components     ⬜⬜⬜⬜⬜ 0%
Phase 6: Features       ⬜⬜⬜⬜⬜ 0%
Phase 7: UI/UX          ⬜⬜⬜⬜⬜ 0%
Phase 8: Toggles        ⬜⬜⬜⬜⬜ 0%
Phase 9: Testing        ⬜⬜⬜⬜⬜ 0%
Phase 10: Production    ⬜⬜⬜⬜⬜ 0%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL                   ⬜⬜⬜⬜⬜ 0%
```

### Current Status
```yaml
current_phase: 1
current_task: "Initialize project"
blockers: []
last_update: null
```

## 🔧 EXECUTION RULES

### For Lovable Agent:

1. **Read First, Build Second**
   - Read ALL specification files before starting
   - Understand the complete scope
   - Identify dependencies between features

2. **Follow Package Tier**
   - Check VITE_PACKAGE_TIER environment variable
   - Skip Pro/Enterprise features if Basic
   - Implement appropriate service layer

3. **Maintain Quality**
   - No shortcuts or placeholders
   - Complete error handling
   - Proper TypeScript types
   - Test as you build

4. **Update Progress**
   - Check tasks as completed
   - Update progress bars
   - Document any blockers
   - Commit regularly

5. **Handle Dependencies**
   - Install exact versions specified
   - No unnecessary packages
   - Check compatibility

## 🚨 IMPORTANT NOTES

### Package Detection
Always check the package tier from environment:
```typescript
const tier = import.meta.env.VITE_PACKAGE_TIER || 'basic'
```

### Error Handling
Every async operation needs error handling:
```typescript
try {
  // operation
} catch (error) {
  // handle appropriately
}
```

### Git Commits
Commit after each completed phase:
```bash
git add .
git commit -m "feat: complete Phase X - [Name]"
```

## 🎯 SUCCESS CRITERIA

The project is complete when:
- [ ] All phases show 100% progress
- [ ] All tests pass
- [ ] Build succeeds without errors
- [ ] No TypeScript errors
- [ ] Lighthouse score > 90
- [ ] Responsive on all devices
- [ ] Accessibility standards met
- [ ] Documentation complete

---

**START IMPLEMENTATION NOW**
Read the specification files and begin with Phase 1.