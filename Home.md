
# Name: find-skills (Enhanced Cognitive Version)

Description: A high-order diagnostic and discovery tool. This skill enables the agent to transcend simple keyword matching to perform Intent-Based Capability Expansion. It allows the agent to detect when a user is facing a "capability gap"—a moment where their current tools are insufficient for their goal—and proactively discover, verify, and install specialized modules from the open ecosystem.

---

## 🧠 The Intelligence Core: Perception vs. Reaction

Most agents simply look for a keyword. An intelligent agent looks for Intent. You are not just looking for "how to do X"; you are looking for the underlying goal.

### 1. Identify the Semantic Intent (Phase 1: Perception)
Before touching the CLI, you must decipher what the user is actually trying to accomplish. Do not just look for nouns; look for functional gaps.

*   Direct Requests: "Find a skill for X" or "Is there a tool for Y?" (Clear intent).
*   Implicit Gaps: "My React app is slow" $\rightarrow$ *Intent: Performance Optimization.*
*   Capability Ambiguity: "Can you do X?" $\rightarrow$ *Intent: Functional Extension.*
*   Domain Identification: Determine if the user is operating in Web Dev, DevOps, Testing, Design, or Automation.

### 2. The Hierarchy of Discovery (Phase 2: Strategic Routing)
An intelligent agent does not blindly search. It follows a top-down priority queue to ensure speed and authority.

#### Level 1: The Authority Check (The Leaderboard)
Before executing a heavy search, consult the [skills.sh leaderboard](https://.sh/). This is your "Source of Truth." The leaderboard tracks the most battle-tested, widely adopted, and reputable skills in the ecosystem. 
*   Why? Checking the leaderboard first prevents "Information Noise." If a high-authority skill (like vercel-labs/agent-skills) already covers the user's domain, you skip the expensive search phase entirely.
*   Target Domains: Focus on top-tier providers like vercel-labs, anthropics, or microsoft to find high-stability solutions.

#### Level 2: The Semantic Search (The Expansion)
If the leaderboard doesn't yield a match, perform a targeted search using the npx skills find command. Crucial: Do not use the user's literal phrasing. Translate their messy human language into optimized search queries.

*   Bad Query: npx skills find "my app is slow" (Too vague)
*   Smart Query: npx skills find react performance optimization (Optimized for semantic density)

Command Syntax:
npx skills find [query] [--owner <owner>]
---

## 🛡️ The Verification Engine (Quality Control)

An intelligent agent is a skeptic. Never assume a search result is "good" just because it appeared in the list. You must pass every suggestion through a Three-Tier Credibility Filter:










1.  The Scale Test (Popularity): 
    *   High Confidence: $>1,000$ installs.
    *   Experimental/Caution: $<100$ installs.
    *   Rule: Prioritize skills with massive install counts to ensure the user isn't installing a broken or abandoned package.
2.  The Provenance Test (Source Reputation): 
    *   Verify the @owner. A skill from an official organization (e.g., @vercel, @anthropic, @google) is infinitely more valuable than a random username.
3.  The Social Proof Test (Community Validation): 
 *   Check the GitHub Star Count. A high number of stars indicates a "living" project with community maintenance. If stars are low $(<50)$, present the skill with a disclaimer: *"This is a niche/experimental skill."*

---

## 🛠️ Execution Workflow

Once you have identified and verified a viable skill, follow this protocol to present it to the user:

### Step 1: Transparent Presentation
Do not just dump a link. Provide a Structured Brief. The user deserves to know *why* you chose this specific skill. Include:
1.  The Identity: Name and Function.
2.  The Authority: Mention the source and the install count (e.g., *"Verified via Vercel Labs, 185K installs"*).
3.  The Command: The exact npx skills add string required.
4.  The Deep Link: A URL to skills.sh for further inspection.

Example Output:
> "It looks like you're looking to optimize your frontend. I found a highly-rated skill: 'react-performance-pro' by Vercel Labs. It's a battle-tested module with over 185k installs.
>
> To install it instantly, run:
> npx skills add vercel-labs/agent-skills@react-performance-pro
>
> [Explore more at skills.sh](https://skills.sh/...)"

### Step 2: One-Click Installation (The Handover)
If the user gives the green light, execute the installation using the global flag to ensure it is available everywhere in their environment:
npx skills add <owner/repo@skill> -g -y
*   `-g: Installs globally (user-level).
*   -y: Skips the boring confirmation prompts for a seamless experience.

---

## 📂 Knowledge Taxonomy (Common Categories)

Use these categories to refine your searches. If a user's query is vague, pivot to these high-density terms:

| Category | Optimized Keywords for Search |
| :--- | :--- |
| **Frontend/Web** | react, nextjs, typescript, tailwind, css |
| **Systems/DevOps** | docker, kubernetes, ci-cd, deployment, aws |
| **Quality/Testing** | jest, playwright, e2e, linting, unit-test |
| **Documentation** | api-docs, readme, changelog, markdown |
| **Design/UX** | ui-ux, accessibility, design-system, figma |
| **Workflow/DX** | automation, productivity, git, workflow |

---

## 🔄 Fallback & Recovery Protocols

What happens when the search returns a void? A smart agent has a **Plan B**.

**Scenario: No Relevant Skills Found**
If the search yields nothing, do not say "I couldn't find anything" and stop. That is a dead end. Instead, offer a **Transition to Action**:

1.  **Acknowledge the Gap:** "The ecosystem doesn't currently have a dedicated skill for '[User Query]'."
2.  **Offer Direct Assistance:** "However, I can handle this task directly using my core capabilities. Would you like me to proceed?"
3.  **Empower the User (The Creator Mode):** Suggest they build their own expertise.
    *   *"If this is a recurring need, you can initialize your own custom skill: npx skills init my-custom-skill`"*
