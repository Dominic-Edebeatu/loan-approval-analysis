# LOAN APPROVAL RATE ANALYSIS

## Business Questions 
  - Which applicant profile has the highest likelihood of loan approval
  - Which factors most strongly influence approval decisions? 

## Dataset 
  - Loan approval dataset from kaggle.com
  - 1,000 loan applicants.
  - Some key features includes annual income, credit score, number of dependents, 
    and employment status.
   
## Tools 
  - PostgreSQL
  - SQL(CTE, Windows function, CASE, UNION, Aggregation)
  - Analytical techniques:
      - Approval rate calculation
      - Percentage contribution
      - Profile comparison

## Analysis
  - Applicants were segmented into:
     - Above / Below average income
     - Above / Below average credit score
     - Above / Below average existing loans
     - Above / Below average dependents
     - Employment categories
  - Approval rate was calculated independently across each profile as: approved applicant / total applicant * 100
  - All segmented approval rates were consolidated into a unified summary table using UNION ALL to allow cross-profile comparison.
    
## Key Insights 
  - Credit score is the strongest predictor of loan approval, with above-average applicants having an 89% approval rate.
  - Applicants with fewer existing loans (87%) and fewer dependents (88%) are significantly more likely to be approved.
  - Employment stability improves approval likelihood, with self-employed and employed applicants outperforming unemployed applicants.
  - While income influences approval decisions, its impact is weaker compared to credit score and existing loans.

## Files 
  - `queries.sql` – SQL queries used in the analysis
