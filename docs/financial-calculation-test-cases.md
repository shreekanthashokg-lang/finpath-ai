# FinPath AI: Financial Calculation Test Cases

## Overview

This document defines test scenarios for FinPath AI's deterministic financial calculation engine.

The purpose is to improve financial accuracy, reliability, transparency, and explainability.

## 1. EMI Calculation Tests

### Test Case 1: Standard Loan EMI

Inputs:
- Principal: ₹100,000
- Annual Interest Rate: 12%
- Tenure: 12 months

Expected Result:
- EMI: Approximately ₹8,884.88

### Test Case 2: Zero Interest Loan

Inputs:
- Principal: ₹120,000
- Annual Interest Rate: 0%
- Tenure: 12 months

Expected Result:
- EMI: ₹10,000

### Test Case 3: Invalid Principal

Inputs:
- Principal: -₹50,000
- Annual Interest Rate: 10%
- Tenure: 12 months

Expected Result:
- Validation error indicating invalid principal.

### Test Case 4: Invalid Tenure

Inputs:
- Principal: ₹100,000
- Annual Interest Rate: 10%
- Tenure: 0 months

Expected Result:
- Validation error indicating invalid tenure.

### Test Case 5: Negative Interest Rate

Inputs:
- Principal: ₹100,000
- Annual Interest Rate: -5%
- Tenure: 12 months

Expected Result:
- Validation error indicating invalid interest rate.

## 2. Debt-to-Income Ratio Tests

### Test Case 6: Standard DTI

Inputs:
- Monthly Income: ₹50,000
- Monthly Debt Obligations: ₹15,000

Expected Result:
- DTI: 30%

### Test Case 7: Zero Income

Inputs:
- Monthly Income: ₹0
- Monthly Debt Obligations: ₹10,000

Expected Result:
- Clear validation error or documented undefined-ratio handling.

## 3. Financial Reliability Principles

All financial calculations should:

- Use deterministic Python logic.
- Validate financial inputs.
- Handle mathematical edge cases.
- Avoid division-by-zero errors.
- Produce reproducible results.
- Explain financial assumptions.
- Distinguish estimates from lender decisions.

## 4. Testing Recommendations

Recommended testing approaches:

- Unit testing
- Boundary-value testing
- Invalid-input testing
- Regression testing
- Calculation consistency testing

## 5. Future Improvements

- Implement automated pytest tests.
- Add continuous integration using GitHub Actions.
- Test financial calculation precision.
- Validate loan comparison calculations.
- Introduce automated regression checks.

## Disclaimer

These are documented test scenarios, not evidence that automated tests have been executed.

Financial outputs are estimates and should not be interpreted as loan approval decisions.
