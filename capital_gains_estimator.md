# Capital Gains Tax Estimator

A browser-based tool for estimating quarterly capital gains tax liability across federal and Minnesota state rates, with per-quarter entry saving and retrieval.

---

## Features

- Entry fields for short-term and long-term gains and losses
- Entry fields for dividends and interest income
- Configurable amount set aside to cover estimated taxes (defaults to $0)
- Live balance field showing the difference between estimated tax owed and amount set aside
- Federal and Minnesota state income tax rate selectors
- Long-term capital gains taxed at a flat 24% federal rate
- Save entries tied to a specific quarter and year
- Retrieve and update previously saved entries by quarter and year

---

## Input Fields
Group input by accounts.

### Short-Term Gains and Losses
| Field | Type | Default | Description |
|---|---|---|---|
| Realized Gains | Number |  | Short-term capital gains realized this year |
| Realized Losses | Number |  | Short-term capital losses realized this year (enter as positive) |

### Long-Term Gains and Losses
| Field | Type | Default | Description |
|---|---|---|---|
| Realized Gains | Number |  | Long-term capital gains realized this year |
| Realized Losses | Number |  | Long-term capital losses realized this year (enter as positive) |

### Dividends and Interest
| Field | Type | Default | Description |
|---|---|---|---|
| Ordinary Dividends and Interest | Number |  | Taxed at the selected federal ordinary income rate |

### Account Types
There are two account types (Brokerage and Cash). Brokerage Accounts have Short-Term Gains and Losses, Long-Term Gains and Losses, and Dividends and Interest.  Cash accounts only have Dividends and Interest.

There are 6 defaulted accounts: SMA, INTL SMA, Joint Brokerage, General, Escrow, Car Savings.  Brokerage accounts are: SMA, INTL SMA, Joint Brokerage.  Cash accounts are: General, Escrow, Car Savings.  

### Reserve
| Field | Type | Default | Description |
|---|---|---|---|
| Amount Set Aside | Number |  | Funds already reserved to cover estimated tax payments |
| Notes | Text | (empty) | Optional note for context, stored with the entry |

### Cards
- Make Accounts cards that can be added by clicking a plus button.  .

---

## Tax Rate Selectors

### Federal Ordinary Income Rate (2024 Married Filer Brackets)
Build selector based on 2026 married filer tax rates for federal taxes.  Use Option, Rate as the fields.  The tax bracket is the option.  Rate corresponds to the actual tax rate for the bracket.

### Minnesota State Income Rate
Build selector based on 2026 married filer tax rates for Minnesota taxes.  Use Option, Rate as the fields.  The tax bracket is the option.  Rate corresponds to the actual tax rate for the bracket.

## federal long term capital gains rate
Determine the federal capital gains tax rate for long term gains and include the Net Investment Income Tax into this rate.

---

## Calculation Logic

### Net Gains
```
Net Short-Term = Short-Term Gains - Short-Term Losses 
Net Long-Term  = Long-Term Gains  - Long-Term Losses 
```

### Loss Offsetting
- If Net Short-Term is negative and Net Long-Term is positive, the short-term loss reduces the taxable long-term gain first, then the short-term basis is zeroed out for tax purposes.
- If Net Long-Term is negative and Net Short-Term is positive, the long-term loss reduces the taxable short-term gain first, then the long-term basis is zeroed out.
- Taxable amounts are floored at $0 for calculation purposes.

### Federal Tax
```
Federal Ordinary Tax = (Taxable Short-Term + Ordinary Dividends and Interest) x Federal Rate
Federal Long-Term Tax = (Taxable Long-Term + Qualified Dividends) x federal long term capital gains rate
Federal Total = Federal Ordinary Tax + Federal Long-Term Tax
```

### Minnesota State Tax
Minnesota taxes all capital gains as ordinary income.
```
MN Taxable = Taxable Short-Term + Taxable Long-Term + Qualified Dividends + Ordinary Dividends and Interest
MN Tax = MN Taxable x MN Rate
```

### Total Estimated Tax
```
Total Estimated Tax = Federal Total + MN Tax
```

### Balance (Dynamic Field)
```
Balance = Amount Set Aside - Total Estimated Tax
```
- Positive balance: funds in reserve exceed the estimate (displayed in green)
- Negative balance: estimated tax exceeds amount set aside (displayed in red)
- A progress bar visualizes the ratio of amount set aside to total tax owed

---

## Summary Display

The summary panel shows the following calculated values, updated dynamically on every input change:

| Row | Value |
|---|---|
| Net Short-Term Gain/Loss | Calculated net, color-coded |
| Net Long-Term Gain/Loss | Calculated net, color-coded |
| Dividends and Interest | Sum of qualified and ordinary income |
| Federal Tax on Short-Term and Ordinary Income | At selected federal rate |
| Federal Tax on Long-Term Gains | At flat 24% |
| Minnesota Tax on All Taxable Gains | At selected MN rate |
| Total Estimated Tax Owed | Sum of all tax lines |
| Amount Set Aside | User-entered reserve |
| **Balance** | Difference, highlighted green or red |

---

## Saving and Retrieval

### Quarter and Year Selector
- Quarter selector: Q1, Q2, Q3, Q4 (defaults to current quarter)
- Year selector: current year plus or minus 5 years (defaults to current year)

### Save
- Clicking **Save Entry** stores all current field values under the selected quarter and year key.
- Saved entries persist in browser `localStorage`.

### Auto-Load
- Changing the quarter or year selector automatically loads the saved entry for that period if one exists.
- If no entry exists for the selected period, the form is not modified.

### Saved Entry List
- All saved entries are listed below the form, sorted by year descending, then quarter descending.
- Each row shows the quarter and year label, optional notes, estimated tax total, and reserve status (over or short).
- Clicking any row loads that entry into the form.
- The active entry is visually highlighted.

### Delete
- The **Delete Entry** button appears when an existing entry is loaded.
- Deletion requires confirmation before removing the entry from storage.

### Clear
- The **Clear** button resets all fields to their defaults without affecting saved data.

---

## Assumptions and Disclaimers

- Long-term capital gains are taxed at a flat federal rate leveraging the 2026 federal tax rate for capital gains
- Qualified dividends are treated as long-term capital gains for federal tax purposes.
- Minnesota does not distinguish between short-term and long-term gains; all are taxed as ordinary income at the selected state rate.
- Loss offsetting is applied within the same category first, then cross-category. Losses exceeding all available gains are not carried forward within this tool.
- Rate brackets shown are for illustrative purposes; users should select the bracket that matches their total taxable income for the year.
- This tool provides estimates only and does not constitute tax advice. Consult a qualified tax professional for guidance specific to your situation.

---

## Technical Notes

- Built as a single-file HTML application with no external dependencies beyond Google Fonts.
- All data stored in browser `localStorage` under the key `cgEntries` as a JSON object keyed by `Q#_YYYY`.
- No server-side components; all calculations are performed client-side in JavaScript.
- Compatible with all modern browsers (Chrome, Firefox, Safari, Edge).
