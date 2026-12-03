# A/B Test Analysis: Multi-Segment Statistical Evaluation

Evaluate four concurrent product experiments across key conversion stages (`begin_checkout`, `add_shipping_info`, `add_payment_info`, `new_account`) to validate traffic split integrity and determine which variants should be rolled out, iterated, or stopped.

🔗 Links: [Google Colab Notebook](https://colab.research.google.com/drive/1bMoHWtVBSE9eEKXFmUDwCkq-v6oq_nKR) • [Tableau Dashboard](https://public.tableau.com/views/ABTestResults_17930949369120/TestHealth?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---
### 🛠 Tech Stack & Methodology
* **SQL (Google BigQuery):** Aggregated event records across 5 tables (`ab_test`, `session`, `session_params`, `order`, `event_params`, `account_session`) using CTEs and `UNION ALL` to align numerators with session denominators.
* **Python (`pandas`, `numpy`, `scipy`, `statsmodels`):** Verified 50/50 sample ratio integrity via Chi-square goodness-of-fit tests (all p ≥ 0.22) and executed 1,810 two-proportion z-tests overall and across 4 segmentation dimensions (`device`, `continent`, `country`, `channel`).
* **Tableau:** Built an interactive dashboard visualizing test health, conversion lifts, and statistical significance across user segments.

---

### 📊 Key Findings
* **Only Test 1 delivered positive checkout gains:** Test 1 significantly increased `add_payment_info` (+12.5%, p = 0.00009), `begin_checkout` (+6.7%, p = 0.0029), and `add_shipping_info` (+6.6%, p = 0.0092), whereas Test 2 showed no statistically significant changes (p > 0.21) and Tests 3 and 4 caused significant conversion drops in `begin_checkout` (-3.4% and -2.4%) and `new_account` (-3.4% in Test 4).

---

### 💡 Business Recommendations
* **Roll out Test 1 and stop the remaining variants:** Deploy Variant 2 from Test 1 to production to capture checkout funnel gains, immediately terminate Tests 3 and 4 to prevent conversion losses, and stop or extend Test 2 only if a smaller effect size is required.

---

### 📁 Repository Structure
```text
ab-test-analysis/
├── README.md                    # Experiment overview, statistical methodology, findings & recommendations
└── ab_test_analysis.ipynb       # BigQuery SQL query, Chi-square split validation & two-proportion z-tests
