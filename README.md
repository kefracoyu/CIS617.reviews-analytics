# CIS617.reviews-analytics




Customer Review Analytics: A Comparative Text Analytics Study of The Restaurant at 1900

Kelly
Park University
CIS 617: Text Analytics
Sahand Hajifar
December 10, 2026
 
Customer Review Analytics: A Comparative Text Analytics Study of The Restaurant at 1900

This report analyzes Google Maps reviews of The Restaurant at 1900 and compares them with reviews of five Kansas City-area restaurants. Of 1,200 sampled review records (200 per business), 902 contained written text. The workflow combined descriptive statistics, VADER sentiment analysis, named entity recognition, latent Dirichlet allocation (LDA), keyword-based complaint classification, TextRank and PEGASUS summarization, and a retrieval-augmented generation (RAG) tool. The Restaurant at 1900 held a 4.8 Google rating, a 4.78 sample mean rating, and 95.4% positive sentiment among text reviews. Among its nine low-star reviews with text, food quality and price/value each appeared in 44.4%. The findings suggest a focused opportunity in food consistency and perceived value rather than a broad service overhaul. Because the low-star subset is small and review periods differ across restaurants, results are directional and should be validated with operational data.
Keywords: customer reviews, sentiment analysis, text analytics, restaurant operations, topic modeling
 
Customer Review Analytics: A Comparative Text Analytics Study of The Restaurant at 1900
A star rating tells a restaurant how a guest felt, but not why. Written reviews fill that gap by describing food, service, atmosphere, and value in guests’ own words. This report analyzes reviews of The Restaurant at 1900 and five local competitors to answer one practical question: What do guests value most, what concerns appear in critical reviews, and how can management use these findings to strengthen the guest experience? The findings support decision-making rather than causal claims. Reviews reflect only the guests who chose to post, and automated models require human interpretation.
The What (Business)
The Restaurant at 1900 is an upscale, fine-dining restaurant in the Kansas City area. Reviewers describe a distinctive and frequently updated menu, professional hospitality, a fine-dining atmosphere, and desserts as central to the experience, and some mention local suppliers and produce grown on the premises. For a restaurant positioned at a premium, guests judge the whole experience—food execution, service, atmosphere, and price—against the expectations the concept creates. Review analysis is therefore especially useful for deciding which strengths to protect and which areas deserve closer attention. Five competitors served as benchmarks: 801 Chophouse, Bar Louie, Capital Grille, J. Gilbert, and Stockhill.





Figure 1 
Rating and sentiment 

 
The How (Description of the Review Dataset)
Reviews were collected with the Apify Google Maps Reviews Scraper (Apify, n.d.), using the same settings for every business: up to 200 English-language reviews, sorted newest first. This produced 1,200 records, of which 902 contained usable written text. Rating-only records were kept for rating statistics but excluded from text analytics. For The Restaurant at 1900, 130 of 200 sampled reviews contained text. Its sample spans July 28, 2022, to November 24, 2026; its Google rating was 4.8 across 394 total reviews; and its sample mean was 4.78, with 5.0% of reviews at three stars or fewer (Table 1).
Table 1
Review Samples by Restaurant
Restaurant	Google rating	Sample	With text	Review date range	Sample mean
801 Chophouse	4.5	200	160	Mar. 18, 2024–Dec. 7, 2026	4.49
Bar Louie	3.9	200	119	May 13, 2019–Jan. 26, 2020	4.20
Capital Grille	4.6	200	154	Sept. 21, 2025–Dec. 9, 2026	4.60
J. Gilbert	4.7	200	187	Oct. 16, 2026–Dec. 10, 2026	4.92
Stockhill	4.5	200	152	Oct. 3, 2025–Dec. 6, 2026	4.41
The Restaurant at 1900	4.8	200	130	July 28, 2022–Nov. 24, 2026	4.78
Note. “With text” is the number of reviews available for text analytics. Dates show the first and last review in each extracted sample.

The sample is suitable for exploratory comparison but has limits. Bar Louie’s reviews date from 2019–2020, while the others are far more recent. Text coverage ranges from 119 to 187 reviews. Low-star text reviews are few at The Restaurant at 1900 (nine) and J. Gilbert (five), so their percentages can shift sharply with one or two added reviews.
The Why (Summary of the Notebook and Results)
The Colab notebook is a repeatable pipeline: collect, prepare, analyze, synthesize, and query. The same stages ran for each restaurant, saved results to separate folders, and fed a final side-by-side comparison. Each step is summarized below with what it means and how the business can use it.
Step 1: Data Collection and Preparation
The notebook set the business, Google Place ID, review limit, and sort order; connected Google Drive; and retrieved reviews through Apify. Fields were renamed, HTML tags removed, ratings converted to numbers, and dates parsed. Consistent settings make comparisons reproducible. Management can repeat the collection on a regular schedule and record the collection date so changes in guest feedback can be tracked over time.
Step 2: Descriptive Statistics and Word Frequency
The notebook calculated review counts, average rating, share of low-star reviews, date ranges, and review length, then counted the share of reviews containing each meaningful word. At The Restaurant at 1900, text reviews averaged 54.3 words. “Food” appeared in 52% of text reviews, “service” in 45%, “experience” in 22%, “staff” in 21%, and “menu” in 15%. Food and service are clearly what guests talk about most. Word counts show topics but not tone, so management should treat them as a starting point and read them alongside sentiment and complaint results.
Step 3: Sentiment Analysis (VADER)
VADER assigned each text review a compound score from −1 to +1, classifying scores of 0.05 or higher as positive and −0.05 or lower as negative (Hutto & Gilbert, 2014). At 1900, 95.4% of text reviews were positive and 3.1% negative, with a mean compound score of 0.753. J. Gilbert had the highest positive share (96.8%); Bar Louie had the lowest (80.7%) and the highest negative share (12.6%). Strong ratings at 1900 are therefore matched by favorable language. Because sentiment can miss mixed experiences; praise for the food alongside criticism of price, for instance, management should investigate whenever ratings and sentiment diverge.

Figure 2
VADER sentiment classification across the six restaurant samples.

 

Step 4: Named Entity Recognition (spaCy)
spaCy’s en_core_web_lg model extracted people, places, organizations, products, and similar entities (Honnibal et al., 2020), after dates, numbers, and the restaurant’s own name were filtered out. At J. Gilbert, 71.7% of text reviews named a person, led by “Abby” (89 mentions). At Bar Louie the share was 32.8%, and at 1900 it was 14.6%. This does not mean 1900’s staff are less effective; guests there may focus more on the menu and overall experience. It does show that recognition of individual team members is rarer in 1900’s reviews. Management can use named praise for team recognition and coaching, and should manually check entities because automated extraction makes mistakes.
Figure 3
Top words & Top Entities

 
Step 5: Topic Modeling (LDA)
After bag-of-words and TF-IDF preparation, LDA grouped co-occurring words into topics (Blei et al., 2003) for all reviews, the 30% most negative, the 30% most positive, and low-star reviews. For 1900, positive topics included excellent, service, food, dessert, cocktails, delicious, experience, atmosphere, and unique, which supports the view that guests value the complete dining experience. A low-star topic model could not be fitted for 1900 because too few low-star text reviews exist. Positive topics show what to protect and promote. For negative feedback, keyword themes and manual reading are more defensible until more reviews accumulate.
Step 6: Comparable Complaint Themes (Keyword Patterns)
Because LDA topics differ by restaurant, a fixed set of regular-expression patterns searched for nine complaint themes: slow service, rude or inattentive staff, food quality, price/value, ambiance/noise, reservations/seating, order accuracy, cleanliness/safety, and drinks/bar. Results appear in Table 2.

Table 2
Most Prominent Complaint Themes in Low-Star Text Reviews
Restaurant	Low-star text reviews (n)	Most prominent themes
801 Chophouse	27	Drinks/bar (38.7%); food quality (37.0%)
Bar Louie	22	Slow service (45.5%); drinks/bar (40.9%)
Capital Grille	18	Food quality (50.0%); slow service (16.7%)
J. Gilbert	5	Reservations/seating (60.0%); slow service (40.0%)
Stockhill	31	Slow service (51.6%); food quality (41.9%)
The Restaurant at 1900	9	Food quality (44.4%); price/value (44.4%)
Note. Percentages are within each restaurant’s low-star text subset. Themes can overlap. Results for 1900 and J. Gilbert are sensitive to small samples.

Figure 4
Low-star comparison

 

Complaints at 1900 center on food quality and perceived value, whereas Bar Louie and Stockhill show recurring slow-service patterns. This does not mean service problems never occur at 1900; the RAG examples include an individual comment about disengaged service. The 44.4% figure describes a handful of reviews (four of nine), not all guests. Management can use it to examine food consistency and whether premium pricing is clearly justified to guests.
Step 7: Summarization (TextRank and PEGASUS)
The notebook summarized the 10 longest high-rated and 10 longest low-rated reviews. TextRank (Mihalcea & Tarau, 2004) selected key sentences from the original text, averaging about 28–29 words. PEGASUS (Zhang et al., 2020) generated shorter paraphrases of about 12–13 words. Extractive summaries are easy to trace to their source; generated ones are compact but may omit nuance. Summaries can support a weekly guest-feedback briefing, with managers opening the original review before acting.
Step 8: Retrieval-Augmented Generation (RAG)
Each review was embedded with all-MiniLM-L6-v2 (Reimers & Gurevych, 2019). For each question, the five most similar reviews were retrieved, and Qwen2.5-3B-Instruct (Qwen Team, 2024) answered using only those reviews, citing review identifiers; a check flagged citations that were not retrieved. For 1900, answers surfaced praise for attentive service, creative and carefully prepared dishes, and local sourcing, alongside concerns about food quality, price expectations, noise, and isolated service lapses. RAG helps managers find examples and context quickly. 
Text Analytics Combined With Numerical Analysis
The clearest example pairs VADER sentiment with numeric star ratings. Each text review received a compound sentiment score, which was then correlated with its star rating. At 1900 the correlation was moderate (r = .58), alongside a 4.78 sample mean rating, a 4.8 Google rating, and 95.4% positive sentiment. Across the six restaurants, correlations ranged from .408 to .795.
Using both methods gives the business three benefits. First, the numbers establish how well the restaurant is performing, and the language confirms that the praise is genuine rather than a rating artifact. Second, the imperfect correlation shows where the two measures diverge: a guest may use warm words yet give a lower rating because of price, portion, or one disappointing dish. Those cases point to specific fixes that a rating alone would hide. Third, pairing the two prevents overreaction. Management can see that a 4.8-rated restaurant with a small cluster of food and value complaints needs targeted investigation, not a wholesale change. The correlation describes association only; it does not show that positive wording causes higher ratings, and it covers only guests who posted reviews.
Figure 5
The Restaurant at 1900’s numerical rating measures and positive text sentiment. The first two values are shown on a five-point scale and normalized for visual comparison; the labels retain their original units.

 

Limitations
The samples are limited to 200 reviews per business, and Bar Louie’s window is much older than the others. Low-star subsets are small, especially at 1900 (nine) and J. Gilbert (five). Keyword dictionaries can miss synonyms or context, and VADER, LDA, entity extraction, and generated summaries can misread nuance. RAG is useful for “what do guests say” questions but not for counting. The results are directional evidence, not causal proof.
Conclusion and Recommended Operational Steps
The Restaurant at 1900 performs strongly in the sampled reviews. Guests appreciate its creative menu, professional hospitality, desserts, and atmosphere. The critical reviews point to a narrow opportunity: food consistency and perceived value. The following steps will help the business act on these findings thoughtfully:
1. Protect what guests already value. Keep reinforcing attentive hospitality, distinctive menu execution, the dining-room atmosphere, and desserts. Share specific positive reviews in pre-shift meetings, and recognize team members by name when guests do.
2. Conduct a focused food-consistency review. Examine the dishes mentioned in low-star feedback, including recipes, plating, temperature, timing, and final quality checks. Compare review dates with menu changes, staffing, ticket times, remakes, and manager recovery notes.
3. Evaluate perceived value before changing prices. Review menu descriptions, portion expectations, and how the story behind premium items is communicated. Use guest comments and item-level sales and comp data before considering any price change.
4. Introduce a monthly guest-feedback scorecard. Track average rating, low-star share, positive and negative sentiment shares, and the share of reviews mentioning food quality and price/value. Report the sample size beside every percentage.
5. Use RAG and summaries to investigate, not to keep score. Use them to locate representative comments, verify each against the original review, and rely on structured counts for trends.
6. Repeat the analysis on comparable time windows. Collect a fresh, consistent sample each month or quarter, using identical settings and aligned periods for all businesses.
Taken together, these steps let the restaurant maintain what works, look closely at a small number of guest concerns, and make decisions grounded in guest voices without overreacting to a few reviews.
 
References

•	Apify. (n.d.). Google Maps Reviews Scraper [Computer software]. https://apify.com/compass/google-maps-reviews-scraper

•	Blei, D. M., Ng, A. Y., & Jordan, M. I. (2003). Latent Dirichlet allocation. Journal of Machine Learning Research, 3, 993–1022. https://www.jmlr.org/papers/v3/blei03a.html

•	Honnibal, M., Montani, I., Van Landeghem, S., & Boyd, A. (2020). spaCy: Industrial-strength natural language processing in Python [Computer software]. https://doi.org/10.5281/zenodo.1212303

•	Hutto, C. J., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for sentiment analysis of social media text. Proceedings of the International AAAI Conference on Web and Social Media, 8(1), 216–225. https://doi.org/10.1609/icwsm.v8i1.14550

•	Mihalcea, R., & Tarau, P. (2004). TextRank: Bringing order into texts. In Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing (pp. 404–411). Association for Computational Linguistics. https://aclanthology.org/W04-3252/

•	Qwen Team. (2024). Qwen2.5 technical report. arXiv. https://arxiv.org/abs/2412.15115

•	Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using Siamese BERT-networks. In Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (pp. 3982–3992). Association for Computational Linguistics. https://doi.org/10.18653/v1/D19-1410

•	Zhang, J., Zhao, Y., Saleh, M., & Liu, P. J. (2020). PEGASUS: Pre-training with extracted gap-sentences for abstractive summarization. In Proceedings of the 37th International Conference on Machine Learning (pp. 11328–11339). PMLR. https://proceedings.mlr.press/v119/zhang20ae.html




