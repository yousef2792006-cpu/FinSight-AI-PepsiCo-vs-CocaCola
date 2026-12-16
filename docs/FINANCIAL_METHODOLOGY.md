# Financial Methodology & Data Architecture

## 1. Audited Source Dataset (`142` Form 10-K Records)
All metrics in **FinSight AI** are grounded in audited SEC Form 10-K filings across **FY2021–FY2024** (`USD Millions`):

| Filing | Entity | Coverage | Reference Pages |
| :--- | :--- | :--- | :--- |
| **2024 PepsiCo Annual Report** | PepsiCo, Inc. (`PEP`) | FY2024 & FY2023 | `p.54–138` (Note 1 `p.70`, P&L `p.61`) |
| **2023 PepsiCo Annual Report** | PepsiCo, Inc. (`PEP`) | FY2022 & FY2021 | `p.54–72` |
| **Coca-Cola 2024 Form 10-K** | The Coca-Cola Company (`KO`) | FY2024 & FY2023 | `p.53–119` (Note 12, Note 20, P&L `p.62`, CF `p.65`) |
| **Coca-Cola 2023 Form 10-K** | The Coca-Cola Company (`KO`) | FY2022 & FY2021 | `p.60–87` |

## 2. Core Financial Formulas & Analytical Models

### 3-Factor DuPont ROE Decomposition
$$\text{ROE} = \text{Net Profit Margin} \times \text{Total Asset Turnover} \times \text{Equity Multiplier}$$
- **PepsiCo (FY2024):** $10.4\% \times 0.92\times \times 5.47\times \approx \mathbf{52.42\%}$ (driven by asset turnover & financial leverage).
- **Coca-Cola (FY2024):** $22.6\% \times 0.47\times \times 3.94\times \approx \mathbf{41.86\%}$ (driven by concentrate-model net margin).

### Working Capital & Cash Conversion Cycle (CCC)
$$\text{CCC} = \text{DIO} + \text{DSO} - \text{DPO}$$
- **PepsiCo (FY2024):** $+46.5\text{d} + 42.0\text{d} - 98.9\text{d} = \mathbf{-10.4\text{ days}}$ (Inventory Turnover `7.8x`, Receivables Turnover `8.7x`).
- **Coca-Cola (FY2024):** $+91.2\text{d} + 27.1\text{d} - 110.1\text{d} = \mathbf{+8.1\text{ days}}$ (Inventory Turnover `4.0x`, Receivables Turnover `13.5x`).

### Free Cash Flow & Dividend Coverage Bridge
$$\text{FCF} = \text{Operating Cash Flow} - \text{Capital Expenditures}$$
- **PepsiCo (FY2024):** $\$12.5\text{B} - \$5.3\text{B} = \mathbf{\$7.19\text{B}}$ (`$7.2B` dividends paid).
- **Coca-Cola (FY2024):** $\$6.8\text{B} - \$2.1\text{B} = \mathbf{\$4.74\text{B}}$ (impacted by one-time `$6.0B` IRS tax deposit; excluding deposit, FCF covers `$8.36B` dividends at `1.28x`).

### Solvency & Interest Coverage
- **Debt Ratio:** Total Liabilities / Total Assets (`KO 73.8%`, `D/E 1.79x`)
- **Times Interest Earned (TIE):** $\text{EBIT} / \text{Gross Interest Expense}$ (`KO 6.03x`, Fixed Charge Coverage `5.13x`)
