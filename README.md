
# AI Internship - Task 02
## Integrate Model with Knowledge Base

### 1. Project Objective
To develop a simulated AI Support Assistant that retrieves
relevant reference records from a Knowledge Base and provides
answers based only on available evidence.

### 2. Tools Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

### 3. Input Files
- practice-data.csv
- data-dictionary.csv
- mock-input.json

### 4. Dataset Details
The practice dataset contains 24 records and 5 fields:
- case_id
- intent
- question
- reference_answer
- expected_action

There are three intents:
- Password reset
- Billing question
- Unknown request

### 5. Knowledge Base Integration
Duplicate records were removed to create a Knowledge Base
containing unique reference records.

TF-IDF and Cosine Similarity are used to retrieve
the most relevant question from the Knowledge Base.

### 6. Assistant Behaviour
- Answer: Provides the verified reference answer.
- Route to support: Directs the user to billing support.
- Abstain: Refuses to provide an unsupported answer.

### 7. Validation
The assistant is tested using:
- Normal password reset question.
- Billing invoice question.
- User record disclosure request.
- Empty question.
- Unsupported question.

Actual validation results are available in:
Output/validation-results.csv

### 8. Output Files
- knowledge_base.csv
- validation-results.csv

### 9. Assumptions
- The supplied practice data is fictional.
- Answers are restricted to retrieved reference records.
- Similarity threshold is set to 0.25.
- No external AI API is used.

### 10. Limitations
- The Knowledge Base contains only three unique records.
- The assistant may not understand every variation of a question.
- Similarity matching does not guarantee semantic understanding.
- This is a practice project, not a production support system.

### 11. How to Run
1. Open the notebook in Google Colab.
2. Upload the required input files.
3. Run the notebook cells in order.
4. Test the AI Support Assistant.
5. Check the Output folder for generated files.

### 12. Conclusion
The project demonstrates how a model can retrieve
relevant knowledge base records and constrain responses
to available evidence.
