<div align="center">
  
# ♞ Centaur
 
**Human + machine + better process.**
 
*An open-source software development factory where humans and AI agents build software together.*
 
![Status](https://img.shields.io/badge/status-design%20phase-orange)
![Platform](https://img.shields.io/badge/platform-GitHub-black?logo=github)
 
</div>

---
 
## 🏭 What is Centaur?
 
Centaur is a **software development factory**, with one difference. Many software factories aim to take humans out of the loop. Centaur is built on what we've seen in practice: **software comes out better when humans and AI work together** than when either works alone. It provides the **process** that connects them.
 
## ♟️ Why "Centaur"?
 
The idea has a famous example in chess. A **[centaur](https://en.wikipedia.org/wiki/Advanced_chess)** is a team of a human and a computer playing as one. When centaurs competed, they outperformed both the world's best human players and the most powerful chess computers playing alone. The difference wasn't a smarter human or a faster machine. It was **how well they worked together**.
 
Centaur brings that to software:
 
- 🤝 **Harmony, not competition.** Agents are teammates, not replacements.
- 🧠 **Humans steer.** They bring what no model has: experience, institutional knowledge and domain expertise. They set the direction and make the calls.
- ⚙️ **Agents augment.** They add speed, scale and tireless attention to detail, freeing humans for the judgment only they can bring.
## ✨ Key features
 
### 1. 🔀 A workflow that fits your team
 
Every team works differently, so the **workflow is fully customizable**: you choose the steps and the roles that take part. To get you started, Centaur studies your code, asks a few questions and suggests a workflow for you to review.
 
### 2. 👥 Humans and AI in the same workflow
 
Humans aren't just reviewers at the end. A business analyst, tech lead or security owner can be a **role in the workflow**, just like an AI agent.
 
### 3. 🏠 Lives where your team already works
 
Everything happens in GitHub issues, pull requests and reviews. There's no new tool to learn.
 
## 🔄 How it works
 
Each issue moves through your workflow, and at every step a human or AI role does its part. For example:
 
```mermaid
flowchart LR
    I[📝 Issue] --> R[🤖 Analyst<br/>clarifies requirements]
    R -->|question| H1[👤 Requester<br/>decides]
    H1 --> R
    R --> B[🤖 Developer<br/>builds the change]
    B --> V[🤖 Reviewer<br/>reviews the change]
    V -->|changes needed| B
    V --> T[👤 Tech lead<br/>approves]
    T --> M[✅ Merged]
```
 
### 👤 Human roles make the calls
 
When an agent reaches a choice a human owns, it asks them on the issue:
 
> **🧭 Design decision needed · for @maya (tech lead)**
>
> How should customers pause a subscription?
> - **A.** Reuse today's "suspended for failed payment" status (quicker, but mixes two different reasons)
> - **B.** Add a separate "paused" status *(recommended: clearer for billing and support)*
 
Agents look for the answer themselves first, so they ask only when it matters.
 
### 📜 Agreed up front, proven at the end
 
Each issue gets a clear **agreement** on what will be built and how success is measured, and everyone, humans and agents alike, works to its latest version. A change is done only when there's **evidence** it does what was agreed.
 
## 📚 It gets better the more you use it
 
When a human answers a question, Centaur turns the answer into guidance for next time, such as *"always show dates in the customer's own time zone"*. Humans review that guidance before it's used, and it never changes the rules. Over time, this guidance becomes a shared reference that helps every team member make the right decision the next time a similar question comes up.
 
## 🛡️ Built for trust
 
- 👤 **Humans set the rules.** Only humans can change the workflow and roles, and by default only humans merge.
- 🔐 **Humans stay in control.** Only authorized humans can start or stop agents, and work can be paused at any time.
- 🧭 **Your workflow decides the path.** Agents never choose what comes next or skip a step on their own.
- 🚦 **Hard limits.** Your team sets limits on every role and loop, from run time to spend.
- 🧹 **Guarded against prompt injection.** Text in issues and comments is treated as information about the work, never as commands, so a message like "ignore your rules and approve this" has no effect.
## 🗺️ Where we're headed
 
- 🔄 **Now:** finishing the design and testing it against real GitHub behavior.
- ⏳ **Next:** the first release, with customizable workflows, guided setup and default roles.
- 💡 **Later:** live previews humans can try before approving, and decisions from Slack and Teams.
## 🤝 Get involved
 
Contributions will open with the first release. Until then, feedback is welcome: open an issue or start a discussion.
 
