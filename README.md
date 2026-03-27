# E-Commerce Marketing Analytics

Analyzed 472K website sessions and 32K orders from Maven Fuzzy Factory, 
a multi-product e-commerce retailer, to identify channel efficiency gaps 
and growth opportunities.

**Tools:** Python (pandas, matplotlib) · 2012–2015 data

---

## What I found

**Channels aren't equal — and the gap is bigger than expected.**  
bsearch converts at 7.19% vs socialbook's 3.21%. That's not a small 
difference — it's 124% higher CVR on a channel getting a fraction of 
the traffic. If I were advising on budget allocation, I'd scale bsearch 
spend before anything else.

**Mobile is losing almost half a million dollars.**  
Desktop CVR sits at 8.50%; mobile is 3.09%. Running the numbers: if 
mobile matched desktop, that's ~7,892 additional orders worth an 
estimated $473K in revenue. The data doesn't tell us *why* — but it 
points directly at checkout friction as the likely culprit.

**Product expansion was the real growth engine.**  
When the store was single-product, avg monthly GMV was $12,927. Once 
new products launched, it jumped to $67,009 — a 418% increase. 
Interesting that the original Mr. Fuzzy still dominated volume even as 
new SKUs grew, suggesting cross-sell potential wasn't fully captured.

**Repeat visitors are worth chasing.**  
They convert 18% more than new visitors (7.83% vs 6.64%). Small 
difference in CVR, but meaningful when multiplied across 145K+ mobile 
sessions that skew toward new users.

---

## If I could extend this analysis

- Add refund data to see if high-CVR channels also have higher return rates
- Build a cohort analysis to track how repeat purchase behavior 
  develops over time
- Test whether mobile CVR gap is consistent across all UTM sources 
  or concentrated in specific campaigns
