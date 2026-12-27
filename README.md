PROJECT TITLE



Problem Statement



Business Objective



Planned technology stack





\## Business Impact



In loan default prediction (LendingClub data, where \*\*Positive = Default\*\*), model errors carry asymmetric financial costs rather than equal weight:



\* \*\*False Negative (FN) — Predicting Repayment when the borrower actually Defaults:\*\* The most critical error. Because the loan has already been disbursed, the lender cannot simply "discontinue service" to recover the funds—resulting in potential loss of principal (\*\*\~$5,000\*\* per error under our assumed cost framework).

\* \*\*False Positive (FP) — Predicting Default when the borrower would have Repaid:\*\* Rejecting a creditworthy applicant results in lost interest income and missed business opportunity (\*\*\~$500\*\* per error under our assumed cost framework).



Because a False Negative is roughly \*\*10× more costly\*\* than a False Positive, accuracy alone is not an adequate metric. Instead, this project will use \*\*cost-based threshold optimization\*\* to tune the classification decision boundary around expected financial loss.

