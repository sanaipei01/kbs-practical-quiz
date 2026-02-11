# Mini Rule-Based Knowledge-Based System (KBS) – Campus Access Decision

## Description
This project implements a simple forward-chaining Knowledge-Based System (KBS) in Python.  
The system determines whether a student is allowed to access the campus based on predefined facts and logical rules.

## How to Run
1. Open `kbs_quiz.ipynb` in VS Code or Jupyter Notebook.  
2. Make sure Python kernel is selected.  
3. Click **Run All Cells**.  
4. Observe inferred facts and the final decision output.

## Base Facts Used
- has_student_id  
- is_registered  
- fees_cleared  
- wearing_mask  

## Rules (IF–THEN Form)
1. IF has_student_id THEN identity_verified  
2. IF wearing_mask THEN health_compliant  
3. IF identity_verified AND is_registered THEN academic_valid  
4. IF academic_valid AND fees_cleared THEN financially_cleared  
5. IF financially_cleared AND health_compliant THEN entry_granted  

## Final Decision Logic
If the fact **entry_granted** exists after inference,  
→ FINAL DECISION: ENTRY GRANTED  
Otherwise,  
→ FINAL DECISION: ENTRY DENIED  

## Student Details
Name: sanaipei Tenkes
Reg Number: 669465

