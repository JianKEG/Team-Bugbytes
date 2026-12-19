# Topic Bank: Team BugBytes
<<<<<<< HEAD
=======

> **Sample for class demonstration.** This file composes of the compilation of Team ByteForge's ideas.

>>>>>>> 2a639269a92a01a18364386c4e914e323f596261
We add one entry after every lab (Labs 01 to 10) using the template from the Laboratory Module. Scores are team averages from 1 to 5. **Interest** is how much we want to spend a thesis term on the idea. **Feasibility** covers data access, compute, skills, and time (5 = easy).

## Proposed Topics

| Idea | Paradigm | Lab | Interest | Feasibility | Status |
| --- | --- | --- | --- | --- | --- |
| HealthForesight: Model That Predicts Malnutrition | Classical machine learning, geospatial | --- | 5 | 4 | Proposed |
| Scholarship Finder | Natural language processing, retrieval-augmented generation | --- | 4 | 4 | Proposed |
| Government Spending Anomaly Finder | Classical machine learning, anomaly detection | --- | 4 | 3 | Proposed |
| --- | --- | --- | --- | --- | --- |

---

## Review of Related Literature List

| Topic | RRL1 | RRL2 | RRL3 | RRL4 | RRL5 |
| --- | --- | --- | --- | --- | --- |
| HealthForesight: Model That Predicts Malnutrition | Siy Van et al. (2022), "Predicting undernutrition among elementary schoolchildren in the Philippines using machine learning algorithms," *Nutrition*, 96, [doi](https://doi.org/10.1016/j.nut.2021.111571) | Ong Yiu et al. (2024), "Applying XGBoost, neural networks, and oversampling in the undernutrition classification of school-aged children in the Philippines," *AIP Conf. Proc.*, 3128(1), [doi](https://doi.org/10.1063/5.0213404) | Jean et al. (2016), "Combining satellite imagery and machine learning to predict poverty," *Science*, 353(6301), pp. 790–794, [doi](https://doi.org/10.1126/science.aaf7894) | --- | --- |
| Scholarship Finder | Nguyen-Hoang et al. (2024), "Advancing scholarship management: A blockchain-enhanced platform with privacy-secure identities and AI-driven recommendations," *IEEE Access*, 12, pp. 168060–168090, [doi](https://doi.org/10.1109/ACCESS.2024.3486078) | Kanwal et al. (2024), "A new framework for scholarship predictor using a machine learning approach," *Intell. Autom. Soft Comput.*, 39(5), pp. 829–854, [doi](https://doi.org/10.32604/iasc.2024.054645) | Bambi et al. (2026), "Scholarship award recommendation system using predictive modeling and ensemble learning," *IJITCS*, 18(3), pp. 45–56, [doi](https://doi.org/10.5815/ijitcs.2026.03.04) | Mahesh et al. (2026), "EduScholar AI: AI-powered scholarship recommendation system," *IJERT*, 15(7), [link](https://www.ijert.org/research/eduscholar-ai-ai-powered-scholarship-recommendation-system-IJERTV15IS070495.pdf) | Serrano et al. (2021), "Ask Iska and IskOU: Analysis of UPOU's chatbot for information support services," *IJODeL*, 7(1), pp. 63–78, [link](https://ijodel.upou.edu.ph/ijodel/article/view/45) |
| Government Spending Anomaly Finder | Fazekas, Tóth, and King (2016), "An objective corruption risk index using public procurement data," *Eur. J. Crim. Policy Res.*, 22(3), pp. 369–397, [doi](https://doi.org/10.1007/s10610-016-9308-z) | --- | --- | --- | --- |
| --- | --- | --- | --- | --- | --- |

---

## 1. HealthForesight: model that predicts malnutrtion

- **Idea:** Estimate each province's child malnutrition rate (stunting, underweight,
wasting) from public data, then show the estimates on a map.
- **Problem it addresses:** National nutrition surveys are expensive and run only every
few years. Between surveys, nutrition offices and DepEd divisions plan feeding
programs with outdated numbers.
- **Closest existing work:** Siy Van et al. (2022) predicted undernutrition for 618 individual
Filipino schoolchildren from household surveys; Ong Yiu et al. (2024) improved on it
with the same data. Jean et al. (2016) estimated poverty from satellite images and
machine learning.
- **Data needed:** Malnutrition
rate from public data such as poverty statistics and satellite night-lights.
- **Compute needed:** Laptop; Python with pandas, scikit-learn, and geopandas for the
map.
- **Biggest risk:** Provincial rates for ages 5 to 10 may not be published. If only under-5
rates exist (OPT+), the thesis switches to early-childhood malnutrition. With about 80
provinces, the dataset is also small.
- **Team interest:** 5/5 · **Feasibility:** 4/5

## 2. Scholarship Finder
- **Idea:** A chatbot that reads official scholarship guidelines (DOST-SEI, CHED, LGU, and university scholarships) and tells a student which ones they may qualify for, citing the exact section and linking the official page. It accepts questions in English, Filipino, or Taglish.
- **Problem it addresses:** Scholarship information is scattered across many sites, each with its own requirements and deadlines. Students miss scholarships they qualify for.
- **Closest existing work:**
    - *Scholarship recommendation with ML:* an [IEEE Access (2024) blockchain scholarship platform](https://doaj.org/article/79054c39cb354384ac1d3e4e8448bf8f) uses a model to predict scholarship qualification (86.75% balanced accuracy); [Kanwal et al. (2024)](https://techscience.com/iasc/v39n5/58466/html) compare SVM, neural networks, KNN, and C4.5 for scholarship eligibility; [Bambi (2026)](https://www.mecs-press.org/ijitcs/ijitcs-v18-n3/IJITCS-V18-N3-4.pdf) uses ensemble learning to recommend awardees; [EduScholar AI](https://www.ijert.org/research/eduscholar-ai-ai-powered-scholarship-recommendation-system-IJERTV15IS070495.pdf) matches student profiles to scholarship schemes. Most of these help committees *select* students; ours helps students *find* scholarships, with citations to the official rules.
    - *Philippine student-support chatbots:* UPOU's [Ask Iska and IskOU (2021)](https://ijodel.upou.edu.ph/ijodel/article/view/45/130) answers student questions; UPOU's [advanced chatbot ecosystem project](https://fics.upou.edu.ph/news/upou-to-launch-four-year-project-on-advanced-chatbot-ecosystem-for-student-support/) is a four-year student-support initiative. Neither focuses on scholarship eligibility.
- **Data needed:** Public scholarship guidelines and announcements, saved as PDFs or web pages with their publication dates.
- **Compute needed:** Colab GPU for a small open model, or a hosted API.
- **Biggest risk:** A wrong "you don't qualify" answer could make a student skip a real chance. Guidelines also change every year.
- **Team interest:** 4/5 · **Feasibility:** 4/5


## 3. Government spending anomaly finder
- **Idea:** Flag unusual government procurement contracts in PhilGEPS for human review: unit prices far above what other agencies paid for the same item, the same suppliers winning repeatedly, and purchases split into many small contracts just under the public-bidding threshold.
- **Problem it addresses:** Overpricing and rigged bids waste public funds. Audits find them late, usually after the money is spent, and no one can manually review every contract.
- **Closest existing work:** Procurement "red flag" indicators from corruption research, such as [Fazekas, Tóth, and King (2016)](https://doi.org/10.1007/s10610-016-9308-z), *An Objective Corruption Risk Index Using Public Procurement Data*. Confirm in the literature review whether anyone has applied them to PhilGEPS.
- **Data needed:** Bid notices and contract awards from the [PhilGEPS Open Data portal](https://philgeps.gov.ph/CmsHomePages/open-data); COA annual audit reports to check our flags against.
- **Compute needed:** Laptop; Python with pandas and scikit-learn (Isolation Forest, simple statistical outlier rules).
- **Biggest risk:** No answer key: there is no official list of "bad" contracts. PhilGEPS records are also incomplete, with missing prices or suppliers.
- **Team interest:** 4/5 · **Feasibility:** 3/5