# Test Results

## Test 1: Normal
- Input: Essay due Dec 3 (8 hours), Quiz Dec 4 (3 hours), Project due Dec 5 (12 hours). Free time: 15 hours.
- Expected: Checklist, status OVERLOADED (23h vs 15h)
- Actual result: 
- Judgment (correct?): 

## Test 2: Incomplete
- Input: Essay due Dec 3, Quiz Dec 4 (3 hours). Free time: 15 hours.
- Expected: NEEDS REVIEW (essay has no hours)
- Actual result: 
- Judgment (correct?): 

## Test 3: Challenging
- Input: Essay due Dec 3 (8 hours, or maybe 5 if I reuse my old draft), Quiz sometime next week (3 hours), Project due Dec 5 (12 hours). About 15 hours, maybe 20.
- Expected: NEEDS REVIEW (unclear values)
- Actual result (before revision): 
- Judgment: 

## Weakness and revision
- Weakness: 
- What I changed: added an `unclear` list to the AI prompt, and the check sends unclear cases to NEEDS REVIEW
- Rerun result: 
- What remains unresolved: