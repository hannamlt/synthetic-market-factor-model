# PS6 Advanced responses

Answer each question in one or two short paragraphs. In Questions 2 and 3, cite
numbers from `results/Report.md`. Replace each `TODO` line with your answer.
Keep the marker lines around each answer, because the checker reads those lines.

## 1. Will the synthetic stocks move together like the real stocks?

Answer this question before you write any code. Your prediction is not graded
for accuracy. The synthetic market draws SPY, each sector factor, and the
stock-specific part of each stock from separate single-asset jump hidden Markov
models. In the real market, the sector factors of Real Estate and Utilities
move together. Will a synthetic stock in Real Estate and a synthetic stock in
Utilities move together as much as two real stocks in those sectors do, without
the Cholesky step and with it? Can four economic factors from FRED, such as the
daily change in the 10-year Treasury yield, take the place of the 11 sector
factors? Will the FRED series add anything to the sector factors? Explain your
predictions.

<!-- answer-1:start -->
Without the Cholesky step, I expect the synthetic market to miss the Real Estate and Utilities pair. Each sector factor is drawn from its own jump hidden Markov model, so the synthetic Real Estate and Utilities factors are independent, and the only thing that links a Real Estate stock to a Utilities stock is SPY. Both sectors are sensitive to interest rates, so their real sector factors should move together, and the real pair should be more correlated than the synthetic pair. With the Cholesky step, the covariance matrix of the factors is kept when the draws are mixed back, so I expect the synthetic pair to move together about as much as the real pair. The same-sector and different-sector averages should already be close without the Cholesky step, because the sector factors and SPY are in the model either way.

I do not expect four FRED series to replace the 11 sector factors. They are market-wide series, and each one should only explain stocks that are directly exposed to it, such as Energy stocks for the oil price or rate-sensitive sectors for the 10-year yield, so most of the extra co-movement within a sector should be lost. I also expect the FRED series to add little on top of the sector factors: the sector factors are built from the residuals of all the stocks, so whatever a FRED series explains about a whole sector should already be inside that sector's factor.
<!-- answer-1:end -->

## 2. What does the Cholesky step add?

Compare two rows with the row **real market**: **market and sectors**, and
**market and sectors, with the Cholesky step**. In which correlation columns
does the Cholesky step make the model match the real market, and why? Was your
prediction about the Cholesky step right?

<!-- answer-2:start -->
Without the Cholesky step, the row market and sectors matches the real market in three columns: same sector (0.453 to 0.524 vs 0.474), different sectors (0.290 to 0.374 vs 0.345), and Energy and Information Technology (0.296 to 0.377 vs 0.310). It misses Real Estate and Utilities, where the whole range 0.239 to 0.323 is far below the real 0.460, and Consumer Staples and Information Technology, where the range 0.256 to 0.324 sits just above the real 0.248. With the Cholesky step, the model matches in all five columns: Real Estate and Utilities moves up to 0.437 to 0.504, and Consumer Staples and Information Technology moves down to 0.212 to 0.283, while the same-sector (0.450 to 0.518) and different-sector (0.308 to 0.386) columns still match.

The reason is that without the Cholesky step each sector factor is drawn on its own, so any two synthetic sector factors are uncorrelated and two stocks in different sectors are linked only through SPY. In the real market the sector factors are correlated: Real Estate and Utilities move together (both load about -10.5 to -10.8 on the 10-year yield in the FRED table), while defensive Consumer Staples and growth Information Technology tend to move in opposite directions once SPY is removed. The Cholesky step keeps the covariance matrix of the factors, so the draws are mixed back with the real correlations: positive for the first pair, which raises the synthetic correlation, and negative for the second, which lowers it. My prediction for Real Estate and Utilities was right. I did not predict the Consumer Staples and Information Technology miss, which shows that the Cholesky step also restores negative links between sectors, not only positive ones.
<!-- answer-2:end -->

## 3. Can the FRED series replace the sector factors, or add to them?

Compare the row **market and FRED series, with the Cholesky step** with the
rows **market and sectors, with the Cholesky step** and **real market**. Can
the four FRED series take the place of the 11 sector factors? Then compare the
row **market, sectors, and FRED series, with the Cholesky step** with the row
**market and sectors, with the Cholesky step**. Does adding the FRED series to
the sector factors make the model match the real market in any new correlation
column? Use the table **FRED series** to explain both answers: which sectors
does fitting step 1 explain better with the FRED series, and by how much? Was
your prediction about the FRED series right?

<!-- answer-3:start -->
No, the four FRED series cannot replace the 11 sector factors. The row market and FRED series, with the Cholesky step misses the same-sector column (0.313 to 0.443 vs 0.474) and the Real Estate and Utilities column (0.230 to 0.343 vs 0.460), the two columns that the row market and sectors, with the Cholesky step matches (0.450 to 0.518 and 0.437 to 0.504). It does match different sectors (0.278 to 0.404), Consumer Staples and Information Technology (0.239 to 0.355), and Energy and Information Technology (0.281 to 0.413), but its ranges are wide, so these matches are weak. Adding the FRED series to the sector factors makes the model match in no new column: market and sectors, with the Cholesky step already matched all five, and the row market, sectors, and FRED series, with the Cholesky step still matches all five with almost the same ranges (for example 0.455 to 0.530 for same sector and 0.427 to 0.482 for Real Estate and Utilities).

The table FRED series explains both results. Fitting step 1 explains much more only for Energy, where the R² rises from 0.27 with SPY to 0.37 with SPY and the FRED series (+0.10), driven by the largest oil-price and breakeven-inflation loadings (0.21 and 27.31). Materials, Real Estate, and Utilities gain 0.03, Financials 0.02, and every other sector 0.01 or less (Information Technology stays at 0.43). Real Estate and Utilities do share a large negative loading on the 10-year yield (-10.77 and -10.50), but that factor explains only about 3 percent more of their variance, so it cannot carry the strong link between the two sectors that their sector factors carry. And because fitting step 2 builds the sector factors from the residuals after SPY, the sector factors already hold the sector-wide part of these exposures, so the FRED series have little left to add. My predictions were right: the FRED series cannot take the place of the sector factors, and they add nothing that the sector factors with the Cholesky step do not already capture.
<!-- answer-3:end -->
