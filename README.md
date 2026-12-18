# SentimentAnalysis_UrbanCompany# CodeAlpha Data Analytics Internship: Sentiment Analysis of Urban Company Reviews

Sentiment and complaint-theme analysis of customer reviews of Urban Company, a home-services marketplace in India.

## Dataset
Kaggle: *Urban Company Reviews* (`Urban_company_reviews.csv`)
220 reviews from March 2018 to February 2024, with date, star rating, review title and review text.

## Questions
1. What is the overall sentiment of the reviews?
2. Does VADER sentiment agree with the star ratings?
3. What are customers complaining about most?
4. Has sentiment changed over time?
5. What can a new service marketplace learn from these complaints?

## Tools
Python, Pandas, Matplotlib, Seaborn, VADER (vaderSentiment), Scikit-learn (metrics), WordCloud, Google Colab

## Method
1. Cleaned text (title and review combined, removed URLs and symbols)
2. Scored each review with VADER and labelled it positive, neutral or negative
3. Compared VADER labels with star-rating labels (1 to 2 negative, 3 neutral, 4 to 5 positive)
4. Counted complaint themes using whole-word keyword matching
5. Checked average sentiment by year

## Key Findings
- The data is overwhelmingly negative: 199 of 220 reviews (90%) have 1 to 2 stars.
- **VADER accuracy against star ratings is 75.5%, lower than the 90.5% of labelling every review negative.** VADER called 43 reviews positive, but only about 7 truly were (precision 0.16), because long angry reviews often contain polite or hopeful words.
- Top complaint themes: poor service quality (48%), pricing or overcharging (47%), refund or warranty problems (35%), customer support (30%), lateness or no-shows (24%), unprofessional behaviour (22%).
- Sentiment is flat at about -0.5 from 2020 to 2023, so there is no sign of improvement. Years with very few reviews (2018, 2019, 2024) are not interpreted.
- Some positive reviews come from service professionals (partners) praising earnings, not from customers.

## Insights for a service marketplace
- Transparent upfront pricing and skilled, vetted workers address the two biggest complaints.
- An easy, honest refund and warranty process builds trust.
- Human-reachable customer support is a differentiator.
- Reliable time slots matter: about 1 in 4 reviews mention lateness.

## Limitations
- Only 220 reviews, mostly 1-star, so the results reflect unhappy reviewers and not all users.
- VADER is a general-purpose lexicon and misreads long, mixed or sarcastic reviews.
- Theme detection uses keywords, so counts are approximate. An early version used partial-word matching and overcounted pricing (80%), which I fixed with whole-word matching.

## Files
- `CodeAlpha_SentimentAnalysis_UrbanCompany.ipynb`: full analysis
- `Urban_company_reviews.csv`: dataset

## Charts
(Add screenshots: VADER vs rating heatmap, complaint themes bar chart, word cloud)
