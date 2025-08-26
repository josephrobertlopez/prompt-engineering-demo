# Alex's Chain of Thought Debugging Workshop
## Master "Let's think step by step" for Better Code Fixes

👨‍💻 **Meet Alex:** Junior developer learning to debug systematically with ChatGPT

---

## 🎯 **COPY THIS: Debug Template**

```
"This [function/system] should [expected behavior] but [actual problem]. Let's debug step by step:

1. What should the logic flow be?
2. Where might the error be occurring?
3. What's the root cause?
4. How do we fix it and prevent it?

Code/Details: [paste here]"
```

---

## 🔴 **Alex's Bad Debugging (Before)**

```
User: "Fix this function"

function calculateDiscount(price, percent) {
  return price - percent;
}
```

**ChatGPT's Vague Response:**
"This function has issues with the percentage calculation. Try multiplying percent by price first."

**Problem:** No systematic analysis, generic fix suggestion

---

## 🟢 **Alex's Good Debugging (After)**

```
User: "This function should apply percentage discount to price but gives wrong results. Let's debug step by step:

1. What should the discount calculation logic be?
2. Where is the current math going wrong?  
3. What's the root cause of incorrect results?
4. How do we fix it and make it robust?

Function: 
function calculateDiscount(price, percent) {
  return price - percent;
}

Test case: calculateDiscount(100, 10) should give $90 (10% off $100)"
```

**ChatGPT's Systematic Response:**
```
Let me debug this step by step:

1. **Expected Logic:** price - (price × percent/100)
   - 10% off $100 = $100 - ($100 × 0.10) = $90

2. **Current Math Problem:** Subtracting percent directly from price
   - Current: 100 - 10 = 90 (accidentally works but wrong logic!)
   - Fails on: calculateDiscount(100, 25) = 75 (should be 75, but wrong reasoning)

3. **Root Cause:** Missing percentage conversion and multiplication
   - Not converting percent to decimal (10 → 0.10)
   - Not multiplying by price to get discount amount

4. **Fix + Prevention:**
```javascript
function calculateDiscount(price, percent) {
  // Input validation
  if (price < 0 || percent < 0 || percent > 100) {
    throw new Error('Invalid input: price must be ≥0, percent must be 0-100');
  }
  
  // Calculate discount: price - (price × percent/100)
  const discountAmount = price * (percent / 100);
  return price - discountAmount;
}

// Alternative cleaner version:
function calculateDiscount(price, percent) {
  if (price < 0 || percent < 0 || percent > 100) {
    throw new Error('Invalid input');
  }
  return price * (1 - percent / 100);
}
```

**Prevention Strategies:**
- Always validate inputs
- Write test cases first
- Use descriptive variable names
- Add comments for business logic
```

---

## 💡 **Practice Scenarios for Alex**

### **Scenario 1: NaN Bug**
```
COPY THIS PROMPT:
"This function should calculate user score but returns NaN. Let's debug step by step:
1. What should the calculation logic be?
2. What causes NaN in JavaScript?
3. Where's the issue in my code?
4. How do we fix and prevent this?

function calculateScore(user) {
  return user.points * user.multiplier + user.bonus;
}

Test: calculateScore({points: 100, multiplier: 2}) returns NaN"
```

### **Scenario 2: Infinite Loop**
```
COPY THIS PROMPT:
"This loop should process array items but hangs the browser. Let's debug step by step:
1. What should the loop logic be?
2. What causes infinite loops?
3. Where's my loop condition failing?
4. How do we fix and add safety?

function processItems(items) {
  let i = 0;
  while (i < items.length) {
    console.log(items[i]);
    if (items[i] === 'skip') continue;
    i++;
  }
}

Hangs on: processItems(['a', 'skip', 'b'])"
```

### **Scenario 3: Async Race Condition**
```
COPY THIS PROMPT:
"This async function should save user data but sometimes fails. Let's debug step by step:
1. What should the async flow be?
2. What causes race conditions?
3. Where might timing issues occur?
4. How do we fix and make it reliable?

async function saveUser(userData) {
  updateDatabase(userData);
  sendEmail(userData.email);
  return 'saved';
}

Sometimes email sends with old data."
```

---

## ✅ **Alex's Debug Checklist**

Before asking ChatGPT:
- [ ] Can I reproduce the bug consistently?
- [ ] What exactly should happen vs what does happen?
- [ ] Do I have a specific test case that fails?
- [ ] Have I checked for obvious issues (typos, undefined variables)?

When prompting:
- [ ] Start with "Let's debug step by step:"
- [ ] Describe expected vs actual behavior
- [ ] Include failing test case or reproduction steps
- [ ] Ask for both fix AND prevention strategies

---

**Next:** Visit `feature/research-tasks` branch for Sam's ReAct research templates! 🔍