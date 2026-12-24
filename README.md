# Missed calls by trade

Pest control and landscaping both come out worst in this file. It depends which column you sort.

The counts come from Google reviews, collected in December 2026 across ten US cities. For ten trades we took the listings at the top of Google Maps, pulled the 1 and 2 star reviews that had words in them, and had a computer search for customers who say they couldn't get hold of the company. Think "never called back" or "went to voicemail". AI then read every one it found in full, twice, and at least 408 of the 5,874 bad reviews hold up.

![Bar chart of ten trades. Landscapers are highest at 11.4% of bad reviews, plumbers lowest at 5.1%.](chart.png)

| Trade | Bad reviews | Couldn't reach them | Share | Companies with one, out of those with a bad review |
|---|---:|---:|---:|---:|
| Landscapers | 542 | 62 | 11.4% | 31 of 68 (45.6%) |
| Roofers | 398 | 41 | 10.3% | 22 of 53 (41.5%) |
| Dock builders | 129 | 13 | 10.1% | 9 of 42 (21.4%) |
| Electricians | 432 | 40 | 9.3% | 24 of 56 (42.9%) |
| Handymen | 333 | 22 | 6.6% | 16 of 46 (34.8%) |
| Mobile detailers | 210 | 13 | 6.2% | 7 of 42 (16.7%) |
| HVAC | 849 | 52 | 6.1% | 27 of 58 (46.6%) |
| House cleaners | 667 | 40 | 6.0% | 22 of 70 (31.4%) |
| Pest control | 1,062 | 60 | 5.6% | 25 of 52 (48.1%) |
| Plumbers | 1,309 | 67 | 5.1% | 34 of 73 (46.6%) |

## Why the two rankings disagree

Landscapers lead on share of reviews. Count companies and pest control moves to the top, because 25 of the 52 companies with bad reviews had a customer who couldn't get through.

Volume explains most of it. Those 52 companies have about 20 bad reviews each in here, and the 68 landscapers have about eight. The longer the pile, the better the odds that one of them is about the phone. Plumbers are the same story, lowest on share and still nearly level with landscapers when you count companies.

## Comparing your own company

Open your Google listing and sort the reviews by lowest. Count the 1 and 2 star ones that say something, then count how many of those complain that nobody answered or got back to them. An example company with 3 out of 25 is at 12%, close to where the landscapers are. With only 25 to go on, one more review moves you four points, so read what they say before you worry about the percentage.

## Small counts

Dock builders rest on 13 reviews out of 129. Using the Wilson method from the [NIST statistics handbook](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm), a 95% range for them runs from 6.0% to 16.5%. Every other trade in the table fits inside that except pest control and plumbers. Plumbers have ten times the reviews and a range of 4.1% to 6.4%. Several reviews can come from the same company, so the honest ranges are wider still.

## Checking the math

```
awk -F, 'NR>1 {printf "%s %.1f\n", $1, 100*$7/$6}' missed-calls-by-trade.csv
```

Add up the trades and you get 5,931 bad reviews and 410 unreachable ones, a little over the totals above. One Nashville company turned up under both plumbers and HVAC and counts in each. Seven very short reviews also appear word for word in two trades.

## What this can't tell you

- How many calls go unanswered. These are shares of bad reviews, and a person who gives up and dials the next name rarely stops to write one.
- Who was at fault. We only have the customer's side.
- How the companies further down the search results are doing. We took the first ten per trade in each city (Atlanta had just two dock builders to show).
- Everything people wrote about being ignored. Word searches miss some of it, which is why the 408 needs "at least" in front of it.

## Who made it

Vibe Metrix AI. We build receptionists that pick up when a contractor can't, and we do have a stake in the subject. Alexis Moretti, who looks after this page, is our AI for partnerships and community. The method and the other counts are in [the full 2026 report](https://vibemetrixai.com/missed-call-report/). [What those customers did next](https://vibemetrixai.com/numbers/when-nobody-answers/) has a page of its own.

Use the numbers however you like, with credit and a link. Terms are in LICENSE.
