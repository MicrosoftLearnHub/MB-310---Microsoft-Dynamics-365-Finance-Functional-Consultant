# Microsoft Certified: Dynamics 365 Finance Functional Consultant Associate (MB-310)

[![Microsoft Certification](https://img.shields.io/badge/Microsoft%20Certified-Dynamics%20365%20Finance%20Functional%20Consultant-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Exam Code](https://img.shields.io/badge/Exam%20Code-MB-310-brightgreen?style=for-the-badge&logo=github)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Passing Score](https://img.shields.io/badge/Passing%20Score-700%2F1000-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Practice Materials](https://img.shields.io/badge/Practice%20Materials-MB-310-orange?style=for-the-badge)](https://www.certsclub.com/microsoft/)

---

## 📖 Table of Contents
1. [Exam Overview](#-exam-overview)
2. [How to Prepare](#-how-to-prepare)
3. [Exam Blueprint & Skills Measured](#-exam-blueprint--skills-measured)
4. [Practice & Preparation Materials](#-practice--preparation-materials)
5. [10 Realistic Demo Practice Questions & Answers](#-10-realistic-demo-practice-questions--answers)
6. [Community Discussion & Study Group](#-community-discussion--study-group)
7. [Detailed Topic Documentation Index](#-detailed-topic-documentation-index)
8. [Official Microsoft Learning Resources](#-official-microsoft-learning-resources)

---

## 🎯 Exam Overview

Exam MB-310 validates functional expertise in configuring and managing Dynamics 365 Finance, General Ledger, Accounts Payable, Accounts Receivable, Cash and Bank Management, Budgeting, Fixed Assets, and financial reporting.

### Quick Facts
| Attribute | Specification |
| :--- | :--- |
| **Exam Code** | **MB-310** |
| **Certification Name** | **Microsoft Certified: Dynamics 365 Finance Functional Consultant Associate (MB-310)** |
| **Passing Score** | 700 / 1000 (Scaled Score) |
| **Official Portal** | [Microsoft Learn Credentials](https://learn.microsoft.com/en-us/credentials/certifications/) |

---

## 🚀 How to Prepare

- 🔗 **Review the Exam MB-310 page for exam registration and other details:**  
  Visit the [Official Microsoft Exam Registration Page](https://learn.microsoft.com/en-us/credentials/certifications/) to review scheduling options via Pearson VUE.
  
- 📚 **Explore the Official Study Guide:**  
  Review the official Microsoft study guide for an itemized breakdown of testable objectives.

- 👥 **Connect with Microsoft Training Services Partners:**  
  Find authorized training partners worldwide at the [Microsoft Training Services Partner Directory](https://learn.microsoft.com/en-us/credentials/support/help#training-services-partners).

---

## 📊 Exam Blueprint & Skills Measured

| Domain / Skill Area | Weighting |
| :--- | :---: |
| **Set up and configure financial management** | **35–40%** |
| **Implement and manage accounts payable and accounts receivable** | **20–25%** |
| **Implement and manage budgeting** | **10–15%** |
| **Manage fixed assets and lease accounting** | **10–15%** |
| **Manage cash and bank and tax management** | **10–15%** |

---

## 💡 Practice & Preparation Materials

For comprehensive practice tests, high-yield scenario questions, and full-length exam simulations, explore the dedicated practice resources for [MB-310](https://www.certsclub.com/microsoft/).

---

## 📝 10 Realistic Demo Practice Questions & Answers

### Question 1 (Domain: General Ledger)
**Scenario / Question:** In Dynamics 365 Finance, which structure defines the valid combinations of main accounts and financial dimensions (such as Business Unit, Department, Cost Center) required for posting journal entries?
- A) Account Structure
- B) Fiscal Calendar
- C) Posting Profile
- D) Ledger Allocation Rule
- **Correct Answer:** **A**
- **Detailed Explanation:** Account Structures define the allowable combinations of main accounts and financial dimensions, enforcing data consistency during financial postings.

---
### Question 2 (Domain: Accounts Payable)
**Scenario / Question:** You need to prevent invoice payment if the unit price on a vendor invoice exceeds the price on the approved Purchase Order by more than 2%. Which feature in Dynamics 365 Finance enforces this matching control?
- A) Accounts Payable 3-way Invoice Matching with Price Tolerance
- B) Bank Reconciliation
- C) General Journal validation
- D) Credit Limit check
- **Correct Answer:** **A**
- **Detailed Explanation:** Invoice matching policies (2-way and 3-way matching) compare purchase orders, product receipts, and vendor invoices against configured percentage tolerances.

---
### Question 3 (Domain: Budget Control)
**Scenario / Question:** An organization wants to prevent purchase requisitions and purchase orders from being submitted if the expense exceeds the remaining available budget for a specific Department and Main Account. Which feature should be enabled?
- A) Budget Control
- B) Fixed Asset Depreciation
- C) Cash Flow Forecasting
- D) Sales Tax Group
- **Correct Answer:** **A**
- **Detailed Explanation:** Budget Control checks budget funds availability at document entry (requisitions, POs, journals), blocking or warning users when expenditures exceed budget limits.

---
### Question 4 (Domain: Fixed Assets)
**Scenario / Question:** Which component in Dynamics 365 Finance manages the financial depreciation schedule, depreciation conventions (e.g., half-year, full-month), and service life for a group of fixed assets?
- A) Fixed Asset Book
- B) Chart of Accounts
- C) Bank Account
- D) Tax Authority
- **Correct Answer:** **A**
- **Detailed Explanation:** Fixed Asset Books (or Depreciation Books) contain the depreciation profile, service life, and convention configurations for asset valuation.

---
### Question 5 (Domain: Cash & Bank Management)
**Scenario / Question:** You need to automatically match electronic MT940 or BAI2 bank statement files against recorded customer and vendor bank transactions in Dynamics 365 Finance. Which feature should you configure?
- A) Advanced Bank Reconciliation
- B) Manual Bank Reconciliation
- C) Budget Register Entry
- D) General Ledger Allocation
- **Correct Answer:** **A**
- **Detailed Explanation:** Advanced Bank Reconciliation imports electronic bank statements (ISO20022, BAI2, MT940) and uses matching rules to automatically reconcile transactions.

---
### Question 6 (Domain: Multi-Currency)
**Scenario / Question:** At month-end, an organization needs to adjust open Accounts Payable vendor balances denominated in Euros (EUR) to reflect the latest spot exchange rate in US Dollars (USD). Which process must be executed?
- A) Foreign Currency Revaluation
- B) Year-end close
- C) Consolidate online
- D) Reversal of journal
- **Correct Answer:** **A**
- **Detailed Explanation:** Foreign currency revaluation recalculates open subledger balances using current exchange rates and posts unrealized gain/loss entries to the General Ledger.

---
### Question 7 (Domain: Accounts Receivable)
**Scenario / Question:** A customer has unpaid invoices overdue by 60 days. You need Dynamics 365 Finance to automatically calculate and post interest charges and generate a collection notice. Which feature handles this?
- A) Interest Notes and Collection Letters
- B) Cash flow forecast
- C) Fixed asset disposal
- D) Budget transfer
- **Correct Answer:** **A**
- **Detailed Explanation:** Credit and collections features generate interest notes based on calculation terms and issue graduated collection letters to delinquent accounts.

---
### Question 8 (Domain: Financial Reporting)
**Scenario / Question:** In Management Reporter / Financial Reporting for Dynamics 365 Finance, which building block defines the visual arrangement of columns (e.g., YTD Actual, Prior Year Actual, Variance, Budget)?
- A) Column Definition
- B) Row Definition
- C) Reporting Tree Definition
- D) Report Definition
- **Correct Answer:** **A**
- **Detailed Explanation:** A Column Definition specifies the period, year, data types (Actual/Budget), and mathematical variance formulas displayed across report columns.

---
### Question 9 (Domain: Sales Tax)
**Scenario / Question:** In Dynamics 365 Finance tax configuration, what determines the intersection between what a customer/vendor is taxed (**Sales Tax Group**) and what a specific item is taxed (**Item Sales Tax Group**)?
- A) Sales Tax Codes common to both groups
- B) Main Account Currency
- C) Bank Branch
- D) Vendor Group
- **Correct Answer:** **A**
- **Detailed Explanation:** The system determines applicable tax codes by finding the intersection (common codes) between the Sales Tax Group and Item Sales Tax Group on a transaction line.

---
### Question 10 (Domain: Intercompany Accounting)
**Scenario / Question:** When Legal Entity A pays an invoice on behalf of Legal Entity B in a multi-company enterprise, which feature automatically creates the offsetting 'Due To / Due From' balancing ledger entries?
- A) Intercompany Accounting Posting Setup
- B) Manual Excel entries
- C) Bank transfer slip
- D) Cash discount terms
- **Correct Answer:** **A**
- **Detailed Explanation:** Intercompany accounting setup automatically posts balancing debit/credit transactions to designated intercompany receivable/payable accounts across legal entities.

---

## 💬 Community Discussion & Study Group

Have questions regarding MB-310 concepts, study plans, or exam strategies?
- 💬 **Ask a question or start a topic:** [GitHub Discussions](https://github.com/MicrosoftLearnHub/MB-310---Microsoft-Dynamics-365-Finance-Functional-Consultant/discussions)
- 🐛 **Report corrections or suggest updates:** [GitHub Issues](https://github.com/MicrosoftLearnHub/MB-310---Microsoft-Dynamics-365-Finance-Functional-Consultant/issues)
- 🤝 **Contribute:** Open a Pull Request to share study notes, architecture diagrams, and review materials.

---

## 📂 Detailed Topic Documentation Index

- 📘 [01-configure-financial-management.md](./docs/01-configure-financial-management.md)
- 📘 [02-accounts-payable-receivable.md](./docs/02-accounts-payable-receivable.md)
- 📘 [03-budgeting-and-forecasting.md](./docs/03-budgeting-and-forecasting.md)
- 📘 [04-fixed-assets-and-leasing.md](./docs/04-fixed-assets-and-leasing.md)
- 📘 [05-cash-bank-and-tax.md](./docs/05-cash-bank-and-tax.md)
- 📘 [06-financial-reporting-and-closing.md](./docs/06-financial-reporting-and-closing.md)
- 📘 [07-official-resources-and-links.md](./docs/07-official-resources-and-links.md)

---

## 🌐 Official Microsoft Learning Resources

- 🌐 [Microsoft Learn Certification Directory](https://learn.microsoft.com/en-us/credentials/certifications/)
- 🌐 [Microsoft Learn Free Interactive Modules](https://learn.microsoft.com/en-us/training/)
- 🌐 [Find a Microsoft Training Services Partner](https://learn.microsoft.com/en-us/credentials/support/help#training-services-partners)

---

### 🛡️ Disclaimer
*This repository contains educational study notes, architecture summaries, and reference documentation compiled from publicly available official Microsoft Learn documentation. Microsoft, Azure, and Microsoft Entra are trademarks of the Microsoft group of companies.*
