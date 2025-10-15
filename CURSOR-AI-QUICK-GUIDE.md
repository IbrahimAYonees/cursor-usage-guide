# 🚀 Cursor AI - Quick Reference Guide

**One-page cheat sheet for effective AI assistance**

---

## 🎯 Question Templates

### **Understanding Code:**
```
✅ "Explain the [feature] architecture in this project"
✅ "What's the difference between [X] and [Y]?"
✅ "How does [pattern] work in this codebase?"
✅ "Show me the flow when [action happens]"
```

### **Implementation:**
```
✅ "What are the steps to add [feature]?"
✅ "Should I use [approach A] or [approach B]?"
✅ "Following project patterns, how do I [task]?"
```

### **Spiking:**
```
✅ "Show me 3 approaches for [problem] with pros/cons"
✅ "Compare [solution A] vs [solution B] for [use case]"
✅ "What are the trade-offs of [approach]?"
```

### **Planning:**
```
✅ "Break down [feature] into tasks with time estimates"
✅ "Organize these tasks by dependencies"
✅ "Create a checklist for implementing [feature]"
```

### **Review:**
```
✅ "Check my implementation and review it"
✅ "Does this follow project conventions?"
✅ "Am I missing anything?"
```

### **Documentation:**
```
✅ "Create documentation for [feature/process]"
✅ "Document the architecture of [module]"
✅ "Generate onboarding guide for [topic]"
```

### **Troubleshooting:**
```
✅ "Getting error: [paste error]
    Running: [paste command]
    What's correct?"
```

---

## ✅ DO's

- ✅ Start with context: "Working on [project] using [stack]"
- ✅ Ask specific, focused questions
- ✅ **Implement first, then ask for review**
- ✅ Ask "why" to understand deeply
- ✅ Validate your understanding
- ✅ Use for spiking - explore approaches
- ✅ Use for planning - organize tasks
- ✅ Use for docs - generate guides
- ✅ Think about architecture first

---

## ❌ DON'Ts

- ❌ Ask vague questions like "How does this work?"
- ❌ Copy-paste code without understanding
- ❌ Ask AI to write everything
- ❌ Accept answers without asking "why"
- ❌ Ask multiple unrelated questions at once
- ❌ Ignore project patterns
- ❌ Let AI make major changes without review
- ❌ Forget to validate AI suggestions

---

## 🔄 Effective Workflow

```
1. Understand  → Ask AI to explain patterns
2. Spike       → Explore approaches with AI
3. Plan        → Break down with AI help
4. Implement   → Code it yourself
5. Review      → Ask AI to review
6. Fix         → Apply feedback
7. Document    → Generate docs with AI
```

---

## 💬 Example Conversations

### **Good Pattern 1: Progressive Learning**
```
You: "Explain the project architecture"
AI:  [Explains layers and patterns]
You: "How does dependency injection work here?"  
AI:  [Clarifies with examples]
You: "Show me steps to add a new service"
AI:  [Provides checklist]
You: [Implements it yourself]
You: "Review my implementation"
AI:  [Reviews with scoring]
```

### **Good Pattern 2: Spiking Before Deciding**
```
You: "I need to implement caching. Show me different approaches
     with pros/cons for a high-traffic API."
AI:  [Shows 4 options: In-memory, Redis, CDN, Database query cache]
     [Explains trade-offs for each]
You: [Chooses Redis based on requirements]
You: [Implements Redis caching yourself]
You: "Review my implementation"
AI:  [Reviews your code]
```

### **Good Pattern 3: Planning Complex Feature**
```
You: "I need to implement user authentication with OAuth.
     Break this down into tasks with time estimates."
AI:  [Creates 12-task checklist with dependencies]
You: [Follows checklist systematically]
You: [Reviews each phase with AI]
```

---

## 🎨 Code Review Pattern

```
1. YOU:    Write code based on understanding
2. YOU:    "Check my implementation and review it"
3. AI:     Automatically finds changes
4. AI:     ✅ What's right
           🟡 What's missing
           🔴 Critical issues
           💡 Improvements
5. YOU:    Fix critical issues
6. YOU:    Consider improvements
7. YOU:    Commit code you understand
```

---

## 🧠 The Balance

```
YOUR RESPONSIBILITY (70%)        AI'S ROLE (30%)
─────────────────────           ────────────────
✅ Architectural decisions   →   💡 Explains options
✅ Write the code           →   🔍 Reviews code  
✅ Make decisions           →   📊 Provides alternatives
✅ Test & validate          →   🧪 Suggests test cases
✅ Code ownership           →   🛡️  Catches mistakes
✅ Project consistency      →   🗺️  References patterns
```

---

## ⚡ Three Key Uses

### **1. Code Spiking** 🚀
```
Purpose: Explore approaches quickly
Example: "Show me 3 ways to implement [feature]"
When:    Before major architectural decisions
Result:  Informed choice of approach
```

### **2. Planning & Organizing** 📋
```
Purpose: Break down complex work
Example: "Break [feature] into tasks with dependencies"
When:    Sprint planning, complex features
Result:  Clear roadmap with estimates
```

### **3. Technical Documentation** 📝
```
Purpose: Generate comprehensive docs
Example: "Document the authentication flow"
When:    After implementing features
Result:  Team knowledge base
```

---

## 🚨 CRITICAL WARNING

```
⚠️  YOU write the code based on YOUR experience
⚠️  Use AI for HELP, not as the primary coder
⚠️  AI may make major changes you don't want
⚠️  AI may use different structure/logic
⚠️  ALWAYS understand code before committing
```

### **Before Accepting AI Code:**

Ask yourself:
1. ❓ Do I understand every line?
2. ❓ Does this follow our project conventions?
3. ❓ Can I explain this in code review?
4. ❓ Is this the approach I would take?
5. ❓ Are there hidden risks?

**If ANY answer is "No"** → Don't use as-is!

---

## 🚦 Quality Check

### **🟢 Healthy AI Usage:**
- You write most code yourself
- AI mainly reviews and explains
- You can defend all decisions
- Code follows project patterns
- You understand "why" not just "how"

### **🔴 Over-Reliance:**
- AI writes most of your code
- You copy without understanding
- Can't explain code in reviews
- Code doesn't match project style
- You skip the learning process

---

## 💡 Pro Tips

### **1. Progressive Questions**
```
Broad    → "Explain the architecture"
Specific → "How does [module] work?"
Detail   → "Show me examples of [pattern]"
Apply    → [Implement yourself]
Validate → "Review my code"
```

### **2. Before Big Changes**
```
"I'm planning to [major change].
What are the implications?
What could go wrong?
Better approaches?"
```

### **3. Learning New Patterns**
```
"Show me examples of [pattern] in this codebase"
"Explain why this pattern is used here"
"What are alternatives and trade-offs?"
```

---

## 🎯 Remember

```
AI Role:         Your Role:
───────          ──────────
Explain          Understand
Review           Write
Suggest          Decide
Guide            Lead
Catch            Test
Document         Own
```

---

## 📚 Quick Commands

```
Understanding:    "Explain [X] in this project"
Spiking:         "Show me 3 approaches for [Y]"
Planning:        "Break down [Z] into tasks"
Implementation:  [You code it]
Review:          "Check my implementation"
Documentation:   "Document [feature]"
```

---

## ⭐ Success Formula

```
Context + Specific Question + Implementation + Review = Success

Example:
"I'm working on a payment system (context).
What's the best approach for retry logic? (specific).
[You implement the chosen approach]
Check my implementation (review)."
```

---

**Print this page and keep it visible while coding!**

---

**Created:** October 2025  
**License:** Free to use and share  
**Version:** 1.0 (Generic)

