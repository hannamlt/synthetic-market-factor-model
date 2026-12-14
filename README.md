# PS6: Does a Synthetic Market Move Together Like the Real Market?

*CHEME 5660 · Cornell University · Fall 2026 · Advanced track · Julia*

A factor model that generates synthetic stock returns: SPY, plus 11 sector factors each drawn from its own jump hidden Markov model, plus idiosyncratic noise. The question is whether the synthetic market reproduces the real market's correlation structure: within sectors, across sectors, and for specific pairs (Real Estate/Utilities, Consumer Staples/IT, Energy/IT). It also tests whether four macroeconomic FRED series (such as the oil price, the 10-year yield and breakeven inflation) can replace the sector factors.

## What I implemented (`src/Advanced.jl`)

| Function | What it does |
|:--|:--|
| `least_squares_fit` | Regresses each stock's growth rate on SPY (and the FRED series) |
| `sector_matrix` | Builds the sector factors from the residuals |
| `unmix_factors` / `mix_factors` | Cholesky decorrelation and re-correlation of the factor draws |
| `compose_growth_rates` | Assembles synthetic growth rates from market, sector and noise terms |
| `economic_factor` | Builds the FRED-based macro factors |

## Key results

- **The Cholesky step is what makes it work.** Without it, the synthetic sector factors are independent, and the model misses Real Estate/Utilities (synthetic 0.24–0.32 against a real 0.46). With it, the model matches the real correlation in all five comparisons: Real Estate/Utilities rises to 0.44–0.50 and Consumer Staples/IT falls into range.
- **Four FRED series cannot replace 11 sector factors.** The macro-only model misses same-sector co-movement (0.31–0.44 against 0.47) and Real Estate/Utilities. Its other matches come from very wide ranges.
- **Adding FRED on top of sectors adds almost nothing.** It explains much more only for Energy (R² from 0.27 to 0.37, through oil and breakeven inflation). Everything else gains 0.03 or less, because the sector factors already absorb what the macro series explain.

Full analysis in [`responses/Advanced.md`](responses/Advanced.md).

## Repository layout

```
src/Advanced.jl          my implementation
responses/Advanced.md    full written analysis (3 questions)
results/Report.md        correlation tables and fit statistics
data/                    FRED levels 2014–2024
explore.jl, config/      exploration script and settings
docs/                    the assignment's mathematical companion (PDF)
ASSIGNMENT.md            original assignment statement
```

## Run it

Requires Julia 1.12.

```bash
julia --project=. --startup-file=no -e "using Pkg; Pkg.instantiate()"
julia --project=. --startup-file=no check_submission.jl
```

All 24 public tests pass.

## Credits

Assignment, data, support code, tests, mathematical companion and the `VLQuantitativeFinancePackage` are by Prof. Jeffrey Varner (Varner Lab, Cornell). My contribution is the implementation in `src/Advanced.jl` and the analysis in `responses/Advanced.md`.
