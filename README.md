# ROOTSIGHT

**Data at the root. Decisions in sight.**

![Status](https://img.shields.io/badge/status-in%20development-1683c9)
![Data](https://img.shields.io/badge/data-13.6%20million%20bank%20records-4f8c00)
![Models](https://img.shields.io/badge/models%20compared-9-f0b400)
![Cost](https://img.shields.io/badge/cost%20to%20use-free-0f1e2a)

### Explore the live platform: [urstrulyghc-5.github.io/rootsight](https://urstrulyghc-5.github.io/rootsight)

ROOTSIGHT lets anyone watch a machine learn from real bank data, see every calculation it makes, and judge whether its recommendations are fair.

---

## 1. What ROOTSIGHT Is

ROOTSIGHT is an interactive platform that explains how machine learning works, from raw data to a business decision. It uses one real banking dataset as its teaching ground and shows how the same method applies to healthcare, retail, human resources, supply chains, agriculture, education and media.

Most machine learning projects show a final score. ROOTSIGHT shows the reasoning behind every prediction, the formula at work with real numbers, and the customers the machine serves poorly.

## 2. The Question at Its Heart

> Can a bank's machine recommend the right product to every customer, and explain why?

| What the data shows | Figure |
|---|---|
| Average products held per customer, May 2016 | 1.33 of 24 |
| Customers holding no product at all | 234,914 (25.2%) |
| New products added over 16 months | 561,710 |
| Products held by VIP customers against graduates | 4.02 against 0.94 |

## 3. The Dataset

| Item | Detail |
|---|---|
| Name | Santander Product Recommendation |
| Source | Banco Santander, published through a public Kaggle competition in 2016 |
| Records | 13,647,309 monthly records |
| Customers | 956,645 anonymised customers in Spain |
| Period | January 2015 to May 2016 |
| Products | 24 banking products |
| Regions | 52 provinces |

**Why this dataset:** it is real rather than generated, it poses a real business problem, it is genuinely big data, and its 17 months of history show what each customer did next. ROOTSIGHT shows summaries and results only and does not republish the raw data.

## 4. What Visitors Can Do

| Section | Experience |
|---|---|
| Start | A guided journey of eight one-screen chapters, following one real customer from raw data to a decision |
| Story | Why ROOTSIGHT exists, the dataset, current research, the research gaps and the Thinking Log |
| Engine Room | The trained model at work: features, a real decision tree, scores, the formula with live numbers, and the final top three |
| Understand | The Root Tree: every concept as a root, branch or leaf, each with a live visual, formula and example |
| Data | A drag-and-drop Data Studio, a living province map and linked charts, each showing how its numbers were calculated |
| Practise | Simulators, Beat the Machine, Drop Your File and the Learning Lab for any table from any field |

## 5. The Machine Learning Behind It

Nine methods were trained on 148,062 real product additions from January to April 2016, then tested on 27,875 customers from May 2016 that none of them had seen. A hit means the customer's real next product appears in the method's top three.

| Method | Hit rate (top 3) |
|---|---|
| Gradient boosting (LightGBM) | **93.8%** |
| Random forest | 93.5% |
| Neural network | 93.5% |
| Logistic regression | 92.9% |
| Support vector machine | 92.4% |
| Decision tree | 92.2% |
| K-nearest neighbours | 91.9% |
| Popularity, with no learning | 71.1% |
| Naive Bayes | 58.0% |

## 6. Fairness and Explainability

ROOTSIGHT measures itself against two principles from the Reserve Bank of India's FREE-AI Committee Report (August 2025): Fairness and Equity, and Understandable by Design.

| Check | Finding |
|---|---|
| Accuracy across 13 customer groups | Between 93% and 97% in every age, income and segment group |
| Who the machine learns from | Graduates are 37.5% of customers but 18.7% of the learning examples |
| Reasons | Every recommendation shows the factors that pushed it up or down |

## 7. Tools

| Stage | Tools |
|---|---|
| Data cleaning and analysis | Python, pandas, NumPy, PyArrow |
| Machine learning | scikit-learn, LightGBM |
| Visuals and interaction | D3.js, Three.js, SVG animation |
| Spreadsheets in the browser | SheetJS |
| Hosting | GitHub Pages |

Every tool used is free. ROOTSIGHT uses no paid API.

## 8. Sources

1. Santander Product Recommendation, Banco Santander, Kaggle, 2016
2. A. L. Samuel, Some Studies in Machine Learning Using the Game of Checkers, IBM Journal, 1959
3. T. M. Mitchell, Machine Learning, McGraw-Hill, 1997
4. D. Laney, 3D Data Management, META Group, 2001
5. I. Goodfellow, Y. Bengio and A. Courville, Deep Learning, MIT Press, 2016
6. P. Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, 2020
7. J. Zhai et al., Actions Speak Louder than Words, arXiv 2402.17152, 2024
8. A. Said, On Explaining Recommendations with Large Language Models, Frontiers in Big Data, 2025
9. Reserve Bank of India, FREE-AI Committee Report, 13 August 2025
10. Province map: es-atlas by Martín González

## 9. Ownership

ROOTSIGHT is created by G Hari Charan, developed with AI assistance under his direction. The idea, questions, direction and every decision are his. It is a purpose-driven platform, built to make machine learning clear to everyone. The Santander data belongs to Banco Santander and is used under Kaggle's competition rules. Open-source libraries remain under their own licences.

## 10. About the Creator

**G Hari Charan**, Creator of ROOTSIGHT

[LinkedIn](https://www.linkedin.com/in/gharicharan/)

© 2026 G Hari Charan. All rights reserved.
