# ECO346 Lab Exam - FA24-BED-102

Registration number: FA24-BED-102 (N = 102)
Focus country: Kyrgyz Republic (k = 102)
Focus district: Duki (k = 102)
World change: W2 (Robinson projection), because N is even
District change: D3 (no weights), because N mod 3 = 0
Language: Python (Google Colab). Code: code/analysis.ipynb. Figures: figures/.

## Q13: World change W2 (Robinson projection)

- Africa's share of area in Robinson: 19.2%
- Europe's share of area in Robinson: 20.7%
- Kyrgyz Republic area in Robinson divided by area in Equal Earth: 0.99
- Figure: figures/fig_lab_w2.svg (Equal Earth beside Robinson, same palette and scale)

Comparison with my prediction:

I predicted that Africa's share would fall and that Kyrgyzstan would look about the same and both were right. Africa's share went from 22.2% in Equal Earth to 19.2% in Robinson, because Robinson inflates high-latitude land such as Europe (17.1% to 20.7%). Kyrgyzstan's area ratio is 0.99, since it lies near 41 degrees north, where Robinson is close to true area. The Chapter 7 idea is that every projection trades off area, shape and distance; only equal-area projections keep areas true so choropleths should use them.

## Q14: District change D3 (no weights)

- Unweighted Fisher-Jenks break values (five classes): 3.26, 8.51, 17.31, 28.82, 42.53
- Duki: unweighted share 0.0%, Fisher-Jenks class 1
- Figure: figures/fig_lab_d3.svg (weighted map beside unweighted map)

Comparison with my prediction:

I predicted that Duki's unweighted share would be about the same as its weighted share and this was right, both are 0.0% and class 1, because none of its 37 sampled households receives foreign remittances and zero times any weight is zero. What I did not predict is that the break values change the top break moves from 37.68 to 42.53, and 12 of 126 districts change class. The Chapter 7 idea is that survey weights make a sample represent the population, so unweighted shares describe only the households surveyed.
