# REPAY Take-Private LBO

An LBO of REPAY Holdings (NASDAQ: RPAY) at Forager Capital's revised **$5.25/share** proposal, built in Python from REPAY's public filings and pro forma for its **$372M acquisition of KUBRA**.

**Background.** Forager Capital, a 12.4% holder, bid $4.80/share for REPAY in April 2026 and raised it to $5.25 in June. REPAY's board rejected both. I wanted to know whether $5.25 could work for a buyer using normal leverage and without counting on a higher exit multiple.

## Results

| Base case | |
|---|---|
| Equity purchase price | $466M ($5.25 × 88.8M diluted shares) |
| Enterprise value | $1,190M |
| EV / PF 2026E EBITDA | 6.2x (on $192.8M) |
| New debt | $871M, 4.5x ($697M term loan B + $174M senior notes) |
| Sponsor equity | $390M (30% of sources) |
| Net leverage | 4.4x at close → 1.6x by 2031 |
| **IRR / MOIC** | **26.4% / 3.2x** |

**Downside case** (3% growth, margin flat at 32%): 16.6% IRR / 2.2x MOIC.

### Projections ($M)

| | PF 2026E | 2027E | 2028E | 2029E | 2030E | 2031E |
|---|---|---|---|---|---|---|
| Revenue | 604 | 634 | 665 | 702 | 741 | 785 |
| EBITDA | 193 | 209 | 226 | 242 | 259 | 275 |
| Free cash flow (before debt paydown) | | 51 | 66 | 81 | 98 | 112 |
| Net debt / EBITDA | 4.4x | 3.8x | 3.2x | 2.7x | 2.1x | 1.6x |

### IRR sensitivity: offer price vs. exit multiple

Debt is re-sized for every offer price.

| Offer price | 5.0x | 5.5x | 6.0x | 6.5x | 7.0x | 7.5x |
|---|---|---|---|---|---|---|
| $4.80 | 20.9% | 24.1% | 27.1% | 29.7% | 32.2% | 34.5% |
| $5.00 | 20.1% | 23.4% | 26.3% | 29.0% | 31.5% | 33.9% |
| **$5.25** | 19.2% | 22.5% | 25.5% | 28.2% | 30.7% | 33.0% |
| $5.50 | 18.2% | 21.6% | 24.6% | 27.3% | 29.9% | 32.2% |
| $5.75 | 17.2% | 20.6% | 23.7% | 26.5% | 29.0% | 31.4% |
| $6.00 | 16.3% | 19.7% | 22.8% | 25.6% | 28.2% | 30.6% |

At the 6.2x entry multiple, the base case returns 26.4%. Even at a 5.0x exit, the deal clears a 19% IRR at Forager's price.

## How the model works

**1. Pro forma EBITDA.** REPAY's FY2026 guidance ($168.5–176M adj. EBITDA, $490–500M revenue) only includes KUBRA from June. I take the guidance midpoints, remove KUBRA's 7-month guidance, and add KUBRA back on a full-year basis. That gives **$192.8M of EBITDA on $604M of revenue (32% margin)**.

**2. Entry price.** $5.25 × 88.8M as-converted shares = $466M of equity. I add the $500M term loan and $287.5M of 2.875% convertible notes due 2029, and subtract $63.8M of cash (all as of Sept 30, 2026). The notes convert at about $13/share, far above the offer, so I treat them as debt repaid at par when control changes.

**3. Debt sizing.** New debt is the lowest of three limits:

| Limit | Max debt |
|---|---|
| 5.0x PF EBITDA | $964M |
| Year-1 EBITDA / interest ≥ 2.0x | $1,341M |
| Sponsor equity ≥ 30% of sources | **$871M ← binding** |

**4. Projections (2027–2031).**
- Revenue grows 5–6% a year, in line with management's 5–6% normalized organic growth guidance.
- EBITDA margin rises from 32% to 35% as KUBRA cost synergies come through. Management targets more than $20M by 2028.
- Capex is mostly capitalized software, at 10–11.5% of revenue.
- Cash taxes are 25%.

**5. Debt schedule.**
- The term loan B pays SOFR + 400 bps (7.5% all-in), amortizes 1% a year and takes 100% of excess cash flow.
- The senior notes pay 9.0% and are repaid at maturity.
- Interest is charged on opening balances, so the model has no circular references.

**6. Exit.** The sponsor sells at the end of 2031 at the 6.2x entry multiple. All of the return comes from EBITDA growth and paying down debt.

## Limitations

- **Stock comp:** adjusted EBITDA adds back stock-based compensation. A sponsor would replace it with a management equity plan, which lowers cash EBITDA.
- **Political media:** this revenue peaks in election years. The projections smooth it out.
- **Taxes:** cash taxes ignore REPAY's NOLs and its tax receivable agreement.
- **Close:** assumed at Dec 31, 2026, with no stub period.
- **Shares:** the count uses Q3 2026 as-converted shares and doesn't separately treat unvested restricted stock.

## Project structure

```
repay-lbo/
├── lbo/
│   ├── assumptions.py   # every input, marked as reported or ASSUMPTION
│   └── model.py         # pro forma, entry, debt sizing, S&U, projections, returns
├── tests/test_model.py  # sources = uses, sizing limits, debt roll-forward
├── run.py               # prints results and writes the Excel output
└── outputs/REPAY_LBO.xlsx
```

## Run it

```bash
pip install -r requirements.txt
python run.py    # base and downside cases; writes outputs/REPAY_LBO.xlsx
pytest           # 6 checks
```

To test a different case, change the inputs in `lbo/assumptions.py` and run again.

## Sources

- [REPAY Q3 2026 earnings release (8-K, Nov 9, 2026)](https://www.sec.gov/Archives/edgar/data/0001720592/000119312526453612/rpay-ex99_1.htm): balance sheet, share count, FY2026 and KUBRA guidance, capex
- [REPAY announces agreement to acquire KUBRA (8-K, Mar 30, 2026)](https://www.sec.gov/Archives/edgar/data/1720592/000119312526133296/rpay-ex99_1.htm): deal terms and financing
- [Forager Capital Schedule 13D/A (Jun 2026)](https://investors.repay.com/static-files/8a34e64a-952c-4c63-89ac-f69ee04985c4): $5.25/share revised proposal
- REPAY convertible notes offering (Jul 2024): $287.5M 2.875% notes due 2029, 76.8182 shares per $1,000

*Built by Tarun Baskaran, December 2026. This is a personal project using public information only. It is not investment advice.*
