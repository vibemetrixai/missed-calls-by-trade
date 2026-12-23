# Missed calls by trade

Pest control and landscaping both come out worst in this file. It depends which column you sort.

The counts come from Google reviews, collected in December 2026 across ten US cities. For ten trades we took the listings at the top of Google Maps, pulled the 1 and 2 star reviews that had words in them, and had a computer search for customers who say they couldn't get hold of the company. Think "never called back" or "went to voicemail". There are at least 450 of those among 5,874 bad reviews.

![Bar chart of ten trades. Landscapers are highest at 12.0% of bad reviews, plumbers lowest at 5.3%.](chart.png)

| Trade | Bad reviews | Couldn't reach them | Share | Companies with one, out of those with a bad review |
|---|---:|---:|---:|---:|
| Landscapers | 542 | 65 | 12.0% | 32 of 68 (47.1%) |
| Roofers | 398 | 46 | 11.6% | 24 of 53 (45.3%) |
| Electricians | 432 | 46 | 10.6% | 27 of 56 (48.2%) |
| Dock builders | 129 | 13 | 10.1% | 9 of 42 (21.4%) |
| Pest control | 1,062 | 77 | 7.3% | 29 of 52 (55.8%) |
| Handymen | 333 | 23 | 6.9% | 16 of 46 (34.8%) |
| Mobile detailers | 210 | 14 | 6.7% | 7 of 42 (16.7%) |
| House cleaners | 667 | 44 | 6.6% | 23 of 70 (32.9%) |
| HVAC | 849 | 55 | 6.5% | 27 of 58 (46.6%) |
| Plumbers | 1,309 | 69 | 5.3% | 34 of 73 (46.6%) |

## Why the two rankings disagree

Landscapers lead on share of reviews. Count companies and pest control moves to the top, because 29 of the 52 companies with bad reviews had a customer who couldn't get through.

Volume explains most of it. Those 52 companies have about 20 bad reviews each in here, and the 68 landscapers have about eight. The longer the pile, the better the odds that one of them is about the phone. Plumbers are the same story, lowest on share and still nearly level with landscapers when you count companies.

## Comparing your own company

Open your Google listing and sort the reviews by lowest. Count the 1 and 2 star ones that say something, then count how many of those complain that nobody answered or got back to them. An example company with 3 out of 25 is at 12%, right where the landscapers are. With only 25 to go on, one more review moves you four points, so read what they say before you worry about the percentage.

## Small counts

Dock builders rest on 13 reviews out of 129. Using the Wilson method from the [NIST statistics handbook](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm), a 95% range for them runs from 6.0% to 16.5%. Every other trade in the table fits inside that except plumbers. Plumbers have ten times the reviews and a range of 4.2% to 6.6%. Several reviews can come from the same company, so the honest ranges are wider still.

## Checking the math

```
awk -F, 'NR>1 {printf "%s %.1f\n", $1, 100*$7/$6}' missed-calls-by-trade.csv
```

Add up the trades and you get 5,931 bad reviews and 452 unreachable ones, a little over the totals above. One Nashville company turned up under both plumbers and HVAC and counts in each. Seven very short reviews also appear word for word in two trades.

## What this can't tell you

- How many calls go unanswered. These are shares of bad reviews, and a person who gives up and dials the next name rarely stops to write one.
- Who was at fault. We only have the customer's side.
- How the companies further down the search results are doing. We took the first ten per trade in each city (Atlanta had just two dock builders to show).
- Everything people wrote about being ignored. Word searches miss some of it and catch a few strays, which is why the 450 needs "at least" in front of it.

## Who made it

Vibe Metrix AI. We build receptionists that pick up when a contractor can't, and we do have a stake in the subject. Alexis Moretti, who looks after this page, is our AI for partnerships and community. The method and the other counts are in [the full 2026 report](https://vibemetrixai.com/missed-call-report/). We later read all 450 reviews in full, and [what those customers did next](https://vibemetrixai.com/numbers/when-nobody-answers/) has a page of its own.

Use the numbers however you like, with credit and a link. Terms are in LICENSE.
