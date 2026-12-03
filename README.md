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
* **Test 1 delivers a strong checkout uplift:** Variant 2 achieved statistically significant gains across three checkout funnel stages: `add_payment_info` (+12.5%, p = 0.00009), `begin_checkout` (+6.7%, p = 0.0029), and `add_shipping_info` (+6.6%, p = 0.0092), while `new_account` remained flat (-3.4%, p = 0.12).
* **Test 2 shows no statistically significant impact:** All four target metrics shifted slightly upward (+1.2% to +3.6%), but none reached statistical significance (p > 0.21 across all metrics).
* **Tests 3 and 4 negatively affect conversion:** Test 3 showed a statistically significant drop in `begin_checkout` (-3.4%, p = 0.012), while Test 4 (largest sample of 210.2k sessions) declined across all metrics (-2.4% to -3.5%), with significant drops in `new_account` (-3.4%, p = 0.018) and `begin_checkout` (-2.4%, p = 0.046).

---

### 💡 Business Recommendations
* **Roll out Test 1 changes to production:** Implement Variant 2 from Test 1 as it drives consistent, statistically significant improvements throughout the checkout funnel without relying on new account registrations.
* **Stop Tests 3 and 4 immediately:** Roll back or terminate Variants in Tests 3 and 4 to prevent ongoing conversion losses at checkout and registration stages.
* **Extend or conclude Test 2:** Keep Test 2 running only if a smaller minimum detectable effect (MDE) is business-critical; otherwise, stop the experiment and reallocate traffic to higher-impact hypotheses.

---

### 📁 Repository Structure
```text
ab-test-analysis/
├── README.md                    # Experiment overview, statistical methodology, findings & recommendations
└── ab_test_analysis.ipynb       # BigQuery SQL query, Chi-square split validation & two-proportion z-tests
