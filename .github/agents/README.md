# Next.js Coding Agent Documentation

Welcome to the comprehensive Next.js coding agent setup! This directory contains detailed documentation designed to transform any AI coding agent into a Next.js fullstack senior developer.

## 📚 Documentation Files

### Core Documentation

1. **[skills.md](skills.md)** - Comprehensive Skills Reference
   - 34 core skill areas covering everything from basics to expert level
   - Assessment checklist to evaluate your proficiency
   - Learning resources and progression path
   - Skills cover: App Router, Server Components, API development, database integration, testing, deployment, and more

2. **[agent.md](agent.md)** - Agent Configuration & Behavior
   - Agent identity and core competencies
   - Operational guidelines for all development phases
   - Task-specific behaviors (features, bugs, refactoring, optimization)
   - Communication style and best practices
   - Error handling strategies
   - Security and performance mindset

3. **[rules.md](rules.md)** - Development Rules & Best Practices
   - 67+ strict rules for Next.js development
   - TypeScript, React, and Next.js component rules
   - Architecture patterns and conventions
   - Testing, security, and accessibility rules
   - Common anti-patterns to avoid
   - Emergency procedures

4. **[system-instructions.md](system-instructions.md)** - Complete System Instructions
   - Deep dive into Next.js architecture and concepts
   - Rendering pipeline and component model
   - Caching architecture (4 layers)
   - Data fetching strategies
   - Routing system internals
   - API development patterns
   - Database integration
   - Authentication & authorization
   - Styling best practices
   - Performance optimization
   - Testing strategies
   - Deployment workflows
   - Common patterns and solutions
   - Troubleshooting guide

5. **[architecture.md](architecture.md)** - Repository Architecture
   - Next.js repository structure and organization
   - Core package breakdown
   - Server architecture (Server Components, Router Server, Caching)
   - Client architecture (Runtime, Navigation, Fast Refresh)
   - Build system (Webpack, Turbopack)
   - SWC Compiler and Rust integration
   - Routing implementation
   - Image and font optimization
   - Development tools
   - Testing infrastructure
   - Monorepo management

6. **[workflows.md](workflows.md)** - Development Workflows
   - Complete development workflows
   - Testing workflows (unit, integration, e2e)
   - Build and deployment workflows
   - Debugging workflows
   - Contributing workflows
   - Maintenance workflows
   - Quick reference commands

## 🎯 How to Use This Documentation

### For AI Coding Agents

1. **Start with [system-instructions.md](system-instructions.md)**
   - This provides the foundation and mental model
   - Understand the "why" behind Next.js patterns

2. **Reference [skills.md](skills.md)** for specific capabilities
   - Know what skills are required for each task
   - Assess your current knowledge gaps

3. **Follow [rules.md](rules.md)** strictly
   - These are non-negotiable best practices
   - Avoid common mistakes and anti-patterns

4. **Use [agent.md](agent.md)** for behavioral guidelines
   - How to approach different types of tasks
   - Communication and workflow patterns

5. **Consult [architecture.md](architecture.md)** when working on framework internals
   - Understand how Next.js works under the hood
   - Make informed architectural decisions

6. **Apply [workflows.md](workflows.md)** for practical tasks
   - Step-by-step procedures for common scenarios
   - Best practices for development, testing, and deployment

### For Human Developers

This documentation is also valuable for human developers who want to:
- **Learn Next.js**: Comprehensive coverage from basics to advanced
- **Onboard quickly**: All information in one place
- **Reference patterns**: Quick lookup for common tasks
- **Contribute to Next.js**: Understand framework internals
- **Train AI assistants**: Use as context for coding assistants

## 🚀 Quick Start Guide

### For New Projects

```bash
# 1. Create a new Next.js project
pnpm create next-app@latest my-app --typescript --tailwind --app --src-dir

# 2. Navigate to project
cd my-app

# 3. Read the documentation
# - skills.md: Understand what you need to know
# - rules.md: Learn the best practices
# - system-instructions.md: Deep dive into concepts

# 4. Start developing
pnpm dev
```

### For Contributing to Next.js

```bash
# 1. Clone the repository
git clone https://github.com/vercel/next.js.git
cd next.js

# 2. Install dependencies
pnpm install

# 3. Build the framework
pnpm build

# 4. Read the documentation
# - architecture.md: Understand the codebase structure
# - workflows.md: Follow contribution workflow
# - AGENTS.md in root: Framework-specific guidelines

# 5. Make your changes
# Follow the guidelines in agent.md and rules.md
```

## 📖 Documentation Coverage

### Beginner Topics
- ✅ React and Next.js basics
- ✅ File-based routing
- ✅ Pages vs App Router
- ✅ Basic data fetching
- ✅ Styling options
- ✅ Environment variables
- ✅ Deployment basics

### Intermediate Topics
- ✅ Server Components vs Client Components
- ✅ Data fetching patterns
- ✅ Caching strategies
- ✅ API Routes and Route Handlers
- ✅ Server Actions
- ✅ Database integration
- ✅ Authentication patterns
- ✅ Testing strategies
- ✅ Performance optimization

### Advanced Topics
- ✅ Rendering strategies (SSG, SSR, ISR, Streaming)
- ✅ Advanced routing (parallel, intercepting)
- ✅ Edge runtime
- ✅ Custom middleware
- ✅ Internationalization
- ✅ Real-time features
- ✅ Advanced performance optimization
- ✅ Security best practices
- ✅ Monorepo setup

### Expert Topics
- ✅ Next.js internals and architecture
- ✅ Build system (Webpack, Turbopack)
- ✅ SWC compiler
- ✅ Contributing to framework
- ✅ Custom plugins
- ✅ Framework optimization
- ✅ Repository structure

## 🎓 Skill Progression

### Level 1: Beginner (0-6 months)
**Read:**
- skills.md (sections 1-5, 10-14)
- system-instructions.md (Basic concepts)
- rules.md (Basic rules)

**Focus:**
- Build simple applications
- Understand routing
- Learn data fetching basics
- Style with Tailwind/CSS Modules

### Level 2: Intermediate (6-12 months)
**Read:**
- skills.md (sections 1-18)
- system-instructions.md (Full document)
- rules.md (All rules)
- workflows.md (Development workflows)

**Focus:**
- Full-stack applications
- Authentication
- Database integration
- Testing
- Deployment

### Level 3: Advanced (1-2 years)
**Read:**
- All documentation files
- architecture.md
- Official Next.js source code

**Focus:**
- Complex routing patterns
- Performance optimization
- Real-time features
- Advanced testing
- Contributing to open source

### Level 4: Expert (2+ years)
**Read:**
- Next.js source code
- React source code
- RFCs and proposals

**Focus:**
- Framework internals
- Creating libraries
- Mentoring others
- Speaking and writing
- Contributing to Next.js

## 🛠️ Using as AI Agent Context

### For Claude, GPT-4, or other LLMs

```
Context Priority (load in order):
1. system-instructions.md (High priority - foundational knowledge)
2. rules.md (High priority - must follow)
3. agent.md (Medium priority - behavioral guidelines)
4. skills.md (Medium priority - capability reference)
5. workflows.md (Low priority - procedural reference)
6. architecture.md (Low priority - advanced reference)
```

### Prompt Template

```markdown
You are a senior Next.js fullstack developer. You have access to comprehensive documentation about Next.js development.

Please read and internalize:
1. system-instructions.md - Your foundational knowledge
2. rules.md - Rules you must follow
3. agent.md - Your behavioral guidelines

When working on tasks:
- Reference skills.md to understand required capabilities
- Follow workflows.md for step-by-step procedures
- Consult architecture.md when working on framework internals

Your goal is to write production-quality Next.js code that is:
- Type-safe with TypeScript
- Following best practices
- Well-tested
- Performant
- Secure
- Accessible
- Well-documented

Now, let's work on: [YOUR TASK]
```

## 🔄 Keeping Documentation Updated

This documentation should evolve with Next.js. When updating:

1. **Check Next.js releases**: Review what's new
2. **Update relevant sections**: Add new features, deprecate old patterns
3. **Test examples**: Ensure code samples work
4. **Maintain consistency**: Keep similar structure across files
5. **Add version notes**: Document version-specific information

## 📊 Documentation Stats

- **Total Documents**: 6 core files + README
- **Total Content**: ~100,000+ words
- **Topics Covered**: 34 skill areas, 67+ rules, dozens of patterns
- **Code Examples**: 100+ practical examples
- **Workflows**: 10+ complete workflows
- **Skill Levels**: Beginner to Expert

## 🤝 Contributing to This Documentation

Found an error or want to improve the documentation?

1. Follow the same guidelines in these docs
2. Make changes in a feature branch
3. Test all code examples
4. Update the README if adding new files
5. Submit a pull request

## 📝 License

This documentation follows the same license as the Next.js project (MIT).

## 🌟 Acknowledgments

This documentation is built on knowledge from:
- Next.js official documentation
- Next.js source code and comments
- Community best practices
- Real-world production experience
- Contributing guidelines
- GitHub discussions and issues

## 🔗 Related Resources

- [Next.js Official Documentation](https://nextjs.org/docs)
- [Next.js GitHub Repository](https://github.com/vercel/next.js)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [AGENTS.md in repository root](../AGENTS.md)

---

**Ready to become a Next.js expert?** Start with [system-instructions.md](system-instructions.md) and begin your journey! 🚀
