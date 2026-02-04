# Case-Based Reasoning (CBR) 

# Student Information
Name: Seline Atieno Ochieng  
Registration Number: 668853  
Course: APT3020B  


# Project Description

This project demonstrates a simple Case-Based Reasoning (CBR) system using Python and Jupyter Notebook.  
The system stores facts about the current situation, compares them with past cases, calculates similarity, and predicts the most likely outcome based on the best matching case.

# What is a CBR?
Case-based reasoning (CBR) is an Artificial Intelligence problem-solving methodology that solves new problems by adapting solutions used for similar past problems rather than relying solely on general rules.

# What the notebook does 

1. Current facts about the situation are added to the system.
2. Previous cases are stored, each with problem facts and an outcome.
3. The system calculates similarity between the current facts and each case’s problem facts.
4. The best matching case is selected, and its outcome is predicted.
5. The notebook prints:
   - Current facts  
   - Match score  
   - Predicted outcome

# Knowledge Used

# Current Facts
- It is cold  *(originality change: changed from "It is raining")*

### Cases
- ["It is raining"] → "Take an umbrella"  
- ["It is cold"] → "Wear a jacket"  *(originality change: added this case)*  
- ["It is sunny"] → "Wear sunglasses"

## Output

Current facts: {'It is cold'}  
Match score: 1  
Predicted outcome: Wear a jacket

---

## Files in Repository

- cbr.ipynb → Jupyter Notebook containing the CBR system  
- README.md → Project documentation  

---

## Tools Used

- Python 3  
- Jupyter Notebook  
- VS Code  
- GitHub  

---

## Author

Seline Atieno Ochieng  
Registration Number: 668853
