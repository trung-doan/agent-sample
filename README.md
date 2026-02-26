# agent-sample

`agent-sample` is a template demonstrating how to configure and run a software agent. It includes a public manifest (`agent.md`) and a private internal implementation (`.agent/`) with skills, rules, knowledge, and workflows.

---

## Structure Overview

```text
/agent-sample
├─ agent.md          # Public manifest & setup guide
└─ .agent/           # Internal modules
   ├─ foundation/    # Roles, standards, rules, skills
   ├─ knowledge/     # Domain knowledge, glossary, assumptions, references
   └─ workflows/     # Task sequences: analysis → design → implementation → review → delivery
```

- **agent.md** – high-level instructions for operators or stakeholders.  
- **.agent/foundation** – defines capabilities, roles, and decision rules.  
- **.agent/knowledge** – stores domain-specific information and reference material.  
- **.agent/workflows** – defines process steps for agent operations.

---

### Detailed Directory Structure

```text
/agent-sample
├─ agent.md                  # Public manifest & setup guide
└─ .agent/                   # Private internal modules
   ├─ foundation/            # Core capabilities, roles, rules, skills
   │  ├─ roles.md            # Defines roles mapping to skill sets
   │  ├─ standards.md        # Output, naming, and formatting standards
   │  ├─ decision_rules.md   # Rules and constraints for decision making
   │  └─ skills/             # Capability-based skills
   │     ├─ index.md         # Overview of all skills
   │     ├─ core.md          # Core skills essential for operations
   │     ├─ analysis.md      # Analysis skills: requirements, data, system
   │     ├─ development.md   # Development skills: frontend, backend, API
   │     ├─ quality.md       # QA, testing, and review skills
   │     ├─ delivery.md      # Deployment, DevOps, release monitoring
   │     └─ management.md    # Planning, coordination, risk management
   ├─ knowledge/             # Domain knowledge and references
   │  ├─ domain/             # Knowledge by focus area
   │  │  ├─ business.md      # Business concepts and context
   │  │  ├─ product.md       # Product features and specifications
   │  │  └─ tech.md          # Technical frameworks and architecture
   │  ├─ glossary.md         # Definitions of terms and acronyms
   │  ├─ assumptions.md      # Default assumptions for reasoning
   │  └─ references.md       # Reference documents and guidelines
   └─ workflows/             # Task execution processes
      ├─ analysis.md         # Steps for requirement and data analysis
      ├─ design.md           # Steps for system/product design
      ├─ implementation.md   # Steps for solution implementation
      ├─ review.md           # Steps for reviewing output and quality
      └─ delivery.md         # Steps for deployment, release, monitoring
```

## Quick Start

1. Install prerequisites listed in [`agent.md`](agent.md).  
2. Clone the repo: `git clone <repo-url>`.  
3. Configure and start the agent following [`agent.md`](agent.md).  
4. Customize behavior by editing `.agent/` files before deployment.

---

## Contribution

- Fork and submit pull requests for changes.  
- Describe modifications clearly and update [`agent.md`](agent.md) if instructions change.  

---

## License & Contact

- See `LICENSE` for usage terms.  
- Open issues to ask questions or request enhancements.
