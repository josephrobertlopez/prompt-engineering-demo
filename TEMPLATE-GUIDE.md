# ChatGPT Template Guide
## Copy-Paste Templates with Real Conversation Examples

---

## 🧠 **Template 1: Chain of Thought Debugging**

### **COPY THIS Template:**
```
"This [code/system] should [expected behavior] but [actual problem]. Let's debug step by step:
1. What should the logic flow be?
2. Where might the error be occurring?
3. What's the root cause?
4. How do we fix it?

[Your code/details here]"
```

### **Real ChatGPT Example:**

**🔴 BAD:**
```
User: "Fix this: function calc(price, tax) { return price + tax * 0.1; }"
ChatGPT: "Try this: function calc(price, tax) { return price + (tax * 0.1); }"
```

**🟢 GOOD:**
```
User: "This function should add tax to price but gives wrong totals. Let's debug step by step:
1. What should the tax calculation be?
2. What's wrong with the current math?
3. How do we fix the order of operations?
Function: function calc(price, tax) { return price + tax * 0.1; }"

ChatGPT: "I see the issue! Let me analyze step by step:
1. Tax should be: price × tax_rate (where tax_rate is like 0.08 for 8%)
2. Current problem: You're using 'tax' as the rate AND multiplying by 0.1
3. Order is wrong: Should be price + (price × tax_rate)
4. Fix: function calc(price, taxRate) { return price + (price * taxRate); }

Example: calc(100, 0.08) = 100 + 8 = $108"
```

---

## 🔍 **Template 2: ReAct Research Method**

### **COPY THIS Template:**
```
"I need to research [topic]. Let me approach this systematically:

THINK: What specific information do I need?
ACT: [First research step/question]
OBSERVE: [Space for ChatGPT's findings]

THINK: What else should I investigate?  
ACT: [Second research step/question]
OBSERVE: [Space for ChatGPT's findings]

THINK: Based on this data, what's my conclusion?"
```

### **Real ChatGPT Example:**

**🔴 BAD:**
```
User: "What's the best JavaScript framework?"
ChatGPT: "React is popular, Vue is simple, Angular is enterprise-ready..."
```

**🟢 GOOD:**
```
User: "I need to choose a JavaScript framework for a small team building a dashboard app. Let me research systematically:

THINK: I need current popularity, learning curve, and team size requirements
ACT: What are the 2024 usage statistics for React, Vue, and Angular?
OBSERVE: [ChatGPT provides current data]

THINK: Now I need to know about learning curves for small teams  
ACT: Compare onboarding time for junior developers on each framework
OBSERVE: [ChatGPT provides learning curve analysis]

THINK: Based on this data, what's best for a 3-person team building dashboards?"

ChatGPT: "Based on my systematic analysis:

OBSERVE (Usage): React 67%, Vue 18%, Angular 15% in 2024
OBSERVE (Learning): Vue: 2-3 weeks, React: 4-6 weeks, Angular: 8-12 weeks
OBSERVE (Team size): Vue optimal for <5 devs, React scales better

CONCLUSION: For your 3-person dashboard team, I recommend Vue.js because:
1. Fastest onboarding (2-3 weeks vs 4+ for others)
2. Perfect team size fit
3. Excellent for dashboard UIs with its reactive system
4. Strong ecosystem without React's complexity"
```

---

## 🌳 **Template 3: Tree of Thoughts Architecture**

### **COPY THIS Template:**
```
"I need to [make decision/solve problem]. Let me explore multiple approaches:

OPTION 1: [First approach]
- Pros: [benefits]
- Cons: [drawbacks] 
- Rating: X/10

OPTION 2: [Second approach]  
- Pros: [benefits]
- Cons: [drawbacks]
- Rating: X/10

OPTION 3: [Third approach]
- Pros: [benefits] 
- Cons: [drawbacks]
- Rating: X/10

Based on this analysis, I recommend [choice] because [reasoning]."
```

### **Real ChatGPT Example:**

**🔴 BAD:**
```
User: "How should I deploy my Node.js app?"
ChatGPT: "You can use Heroku, AWS, or DigitalOcean. Each has benefits..."
```

**🟢 GOOD:**
```
User: "I need to deploy a Node.js API for 10k daily users on a $200/month budget. Let me compare approaches:

OPTION 1: Heroku
- Pros: Zero DevOps, instant deploy, great for MVPs
- Cons: Expensive at scale, limited customization
- Rating: 6/10

OPTION 2: AWS Lambda + API Gateway
- Pros: Pay per request, infinite scale, serverless  
- Cons: Cold starts, vendor lock-in, complex monitoring
- Rating: 8/10

OPTION 3: DigitalOcean Droplet + Docker
- Pros: Predictable costs, full control, simple scaling
- Cons: Need DevOps knowledge, manual monitoring setup
- Rating: 7/10

Based on this analysis, what's your recommendation for my specific requirements?"

ChatGPT: "For your specific case (10k daily users, $200 budget), I recommend OPTION 2: AWS Lambda + API Gateway because:

**Cost Analysis:**
- 10k daily = 300k monthly requests  
- Lambda cost: ~$25/month (vs $150+ for equivalent Heroku)
- API Gateway: ~$30/month
- Total: ~$55/month (well under budget)

**Why it beats others:**
1. vs Heroku: 3x cheaper at your scale
2. vs DigitalOcean: No server management, automatic scaling
3. Perfect fit: Serverless handles traffic spikes naturally

**Next steps:** Set up AWS SAM for local development, implement proper error handling for cold starts."
```

---

## 📋 **Template 4: Structured Code Review**

### **COPY THIS Template:**
```
"Review this code for:
1. FUNCTIONALITY: Does it work as intended?
2. SECURITY: Any vulnerabilities?  
3. PERFORMANCE: Any bottlenecks?
4. MAINTAINABILITY: Is it readable and well-structured?
5. TESTING: Is it testable?

Code: [paste here]

Provide ratings (1-10) for each category and specific actionable feedback."
```

### **Real ChatGPT Example:**

**🔴 BAD:**
```
User: "Review this code: function login(user, pass) { if(user == 'admin' && pass == '123') return true; }"
ChatGPT: "This code has security issues. Don't hardcode passwords..."
```

**🟢 GOOD:**
```
User: "Review this login function for:
1. FUNCTIONALITY: Does it work as intended?
2. SECURITY: Any vulnerabilities?
3. PERFORMANCE: Any bottlenecks? 
4. MAINTAINABILITY: Is it readable and well-structured?
5. TESTING: Is it testable?

Code: function login(user, pass) { if(user == 'admin' && pass == '123') return true; }

Provide ratings (1-10) for each category and specific actionable feedback."

ChatGPT: "**SECURITY AUDIT RESULTS:**

1. **FUNCTIONALITY: 3/10** 
   - ❌ Only handles one hardcoded user
   - ❌ No error handling or validation
   - ❌ Returns undefined for invalid credentials

2. **SECURITY: 1/10** 
   - 🚨 CRITICAL: Hardcoded credentials in source code
   - 🚨 CRITICAL: Plain text password comparison
   - 🚨 HIGH: No rate limiting or brute force protection
   - 🚨 MEDIUM: Uses loose equality (==) instead of strict (===)

3. **PERFORMANCE: 7/10**
   - ✅ Fast execution
   - ⚠️ Could be optimized with early returns

4. **MAINTAINABILITY: 2/10**
   - ❌ Hardcoded values make it impossible to maintain
   - ❌ No documentation or type hints
   - ❌ Non-descriptive variable names

5. **TESTING: 2/10**
   - ❌ Hardcoded dependencies make unit testing difficult
   - ❌ No separation of concerns

**RECOMMENDED FIXES:**
```javascript
async function authenticateUser(username, password, userService, hashService) {
  // Input validation
  if (!username || !password) {
    throw new Error('Username and password required');
  }
  
  // Retrieve user from database
  const user = await userService.findByUsername(username);
  if (!user) {
    return { success: false, message: 'Invalid credentials' };
  }
  
  // Verify password hash
  const isValidPassword = await hashService.compare(password, user.passwordHash);
  if (!isValidPassword) {
    return { success: false, message: 'Invalid credentials' };
  }
  
  return { success: true, userId: user.id };
}
```

**SECURITY IMPROVEMENTS:**
- ✅ Password hashing with bcrypt
- ✅ Database-driven user management  
- ✅ Proper error messages (no information leakage)
- ✅ Dependency injection for testability"
```

---

## 🎯 **Quick Reference**

**Use Chain of Thought when:** Debugging, problem-solving, step-by-step analysis
**Use ReAct when:** Research, technical decisions, gathering information  
**Use Tree of Thoughts when:** Comparing options, architecture decisions
**Use Structured Templates when:** Code reviews, documentation, consistency

**Remember:** The best prompt engineering technique is the one you actually use consistently! 🚀