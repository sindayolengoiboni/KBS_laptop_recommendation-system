# Test Cases Documentation - Laptop Recommendation System

## Overview
This document presents 5 comprehensive test cases demonstrating the system's ability to reason, make recommendations, and explain decisions.

---

## Test Case 1: The Hardcore Gamer

### Input Facts:
- **Budget:** High (>$1500)
- **OS Preference:** Windows
- **Use Cases:** ☑️ Gaming
- **Features:** ☑️ Large Screen (15-inch+), ☑️ Large Storage (512GB+ SSD)

### Expected Reasoning Path:
1. Gaming → needs_high_performance (R1)
2. High Budget + needs_high_performance → recommends_high_end (R7)
3. recommends_high_end + Gaming → final_rec_gaming_laptop (R15)

### Expected Output:
**Recommendation:** High-End Gaming Laptop
- **Specs:** Intel i7/i9 or Ryzen 7/9, RTX 4060-4080, 16-32GB RAM, 1TB SSD
- **Price Range:** $1500-$3000

### Actual Result:
✅ **PASS** - System correctly recommended High-End Gaming Laptop

### Explanation Trace:

STEP 1: Rule R1 Fired
IF: 'Primary use: Gaming and entertainment'
THEN: Gaming requires high-performance CPU and GPU
DERIVED: 'needs_high_performance'
STEP 2: Rule R7 Fired
IF: 'Budget above $1500 (premium)' AND 'needs_high_performance'
THEN: High budget + high performance = High-end laptop recommendation
DERIVED: 'recommends_high_end'
STEP 3: Rule R15 Fired
IF: 'recommends_high_end' AND 'Gaming'
THEN: High-end + Gaming = High-End Gaming Laptop
DERIVED: 'final_rec_gaming_laptop'



---

## Test Case 2: The Traveling Professional

### Input Facts:
- **Budget:** High (>$1500)
- **OS Preference:** macOS
- **Use Cases:** ☑️ Student / General Productivity
- **Features:** ☑️ High Portability (Lightweight), ☑️ Long Battery Life (8+ hrs)

### Expected Reasoning Path:
1. Portability → prioritizes_mobility (R5)
2. Battery Life → prioritizes_mobility (R6)
3. High Budget + prioritizes_mobility → recommends_ultrabook (R10)
4. recommends_ultrabook + macOS → final_rec_macbook_air (R13)

### Expected Output:
**Recommendation:** MacBook Air (M4/M5)
- **Specs:** Apple M4/M5 chip, 8-16GB RAM, 256-512GB SSD, 15-18hr battery
- **Price Range:** $1099-$1499

### Actual Result:
✅ **PASS** - System correctly recommended MacBook Air

### Explanation Trace:
STEP 1: Rule R5 Fired
IF: 'Requires lightweight, portable design'
THEN: Portability need indicates mobile usage priority
DERIVED: 'prioritizes_mobility'
STEP 2: Rule R6 Fired
IF: 'Needs 8+ hours battery life'
THEN: Long battery life requirement indicates mobile usage
DERIVED: 'prioritizes_mobility'
STEP 3: Rule R10 Fired
IF: 'Budget above $1500 (premium)' AND 'prioritizes_mobility'
THEN: High budget + mobility = Premium ultrabook recommendation
DERIVED: 'recommends_ultrabook'
STEP 4: Rule R13 Fired
IF: 'recommends_ultrabook' AND 'Prefers macOS operating system'
THEN: Ultrabook + macOS = MacBook Air recommendation
DERIVED: 'final_rec_macbook_air'




---

## Test Case 3: The Budget Student

### Input Facts:
- **Budget:** Low (<$1000)
- **OS Preference:** Windows
- **Use Cases:** ☑️ Student / General Productivity
- **Features:** ☑️ Long Battery Life (8+ hrs)

### Expected Reasoning Path:
1. Battery Life → prioritizes_mobility (R6)
2. Low Budget + Student → recommends_budget_student (R12)
3. recommends_budget_student → final_rec_budget_student

### Expected Output:
**Recommendation:** Budget Student Laptop
- **Specs:** Intel i3/Ryzen 3, 8GB RAM, 256GB SSD, 6-8hr battery
- **Price Range:** $400-$700

### Actual Result:
✅ **PASS** - System correctly recommended Budget Student Laptop

### Explanation Trace:
STEP 1: Rule R6 Fired
IF: 'Needs 8+ hours battery life'
THEN: Long battery life requirement indicates mobile usage
DERIVED: 'prioritizes_mobility'
STEP 2: Rule R12 Fired
IF: 'Budget under $1000 (entry-level)' AND 'Primary use: Student/general productivity'
THEN: Low budget + student use = Budget student laptop
DERIVED: 'recommends_budget_student'
STEP 3: Final recommendation extracted
OUTPUT: 'final_rec_budget_student'





---

## Test Case 4: The Video Editor

### Input Facts:
- **Budget:** High (>$1500)
- **OS Preference:** Windows
- **Use Cases:** ☑️ Content Creation (Video/Photo)
- **Features:** ☑️ Large Screen (15-inch+), ☑️ Large Storage (512GB+ SSD)

### Expected Reasoning Path:
1. Content Creation → needs_high_performance (R2)
2. Content Creation → needs_dedicated_gpu (R3)
3. High Budget + needs_high_performance → recommends_high_end (R7)
4. recommends_high_end + Content Creation → final_rec_creator_workstation (R16)

### Expected Output:
**Recommendation:** Creator Workstation
- **Specs:** Intel i9/Ryzen 9, RTX 4070+, 32GB RAM, 1TB+ SSD, 15-17" 4K display
- **Price Range:** $1800-$3500

### Actual Result:
✅ **PASS** - System correctly recommended Creator Workstation

### Explanation Trace:
STEP 1: Rule R2 Fired
IF: 'Primary use: Video/photo editing and design'
THEN: Content creation demands high-performance processor
DERIVED: 'needs_high_performance'
STEP 2: Rule R3 Fired
IF: 'Primary use: Video/photo editing and design'
THEN: Content creation requires dedicated GPU
DERIVED: 'needs_dedicated_gpu'
STEP 3: Rule R7 Fired
IF: 'Budget above $1500 (premium)' AND 'needs_high_performance'
THEN: High budget + high performance = High-end laptop recommendation
DERIVED: 'recommends_high_end'
STEP 4: Rule R16 Fired
IF: 'recommends_high_end' AND 'Content Creation'
THEN: High-end + Content Creation = Creator Workstation
DERIVED: 'final_rec_creator_workstation'