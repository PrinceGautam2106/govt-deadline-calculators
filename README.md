# govt-deadline-calculators

Free open-source calculators for UAE Emirates ID & visa overstay fines and US security deposit deadlines — by [GovtClear](https://govtclear.com) & [GetDepositRescue](https://getdepositrescue.com).

## UAE Emirates ID Late Renewal Fine Calculator (JavaScript)

Emirates ID holders have a **30-day grace period** after expiration before late renewal fines accrue at **AED 20 per day** (capped at AED 1,000).

```javascript
/**
 * Calculate UAE Emirates ID renewal grace period and late fine.
 * @param {string|Date} expiryDate - Emirates ID expiration date (YYYY-MM-DD or Date)
 * @param {string|Date} renewalDate - Renewal submission date (defaults to today)
 * @returns {{ graceEndDate: string, lateDays: number, fineAED: number }}
 */
export function calculateEmiratesIdFine(expiryDate, renewalDate = new Date()) {
  const MS_PER_DAY = 1000 * 60 * 60 * 24;
  const GRACE_DAYS = 30;
  const DAILY_FINE_AED = 20;
  const MAX_FINE_AED = 1000;

  const expiry = new Date(expiryDate);
  const renewal = new Date(renewalDate);

  const graceEnd = new Date(expiry.getTime() + GRACE_DAYS * MS_PER_DAY);
  const diffDays = Math.floor((renewal.getTime() - graceEnd.getTime()) / MS_PER_DAY);
  const lateDays = Math.max(0, diffDays);
  const fineAED = Math.min(MAX_FINE_AED, lateDays * DAILY_FINE_AED);

  return {
    graceEndDate: graceEnd.toISOString().split("T")[0],
    lateDays,
    fineAED,
  };
}

// Example usage:
// console.log(calculateEmiratesIdFine("2026-01-01", "2026-02-15"));
// -> { graceEndDate: "2026-01-31", lateDays: 15, fineAED: 300 }
```

## Related Free Privacy-First Tools

- **[GovtClear](https://govtclear.com)** — UAE Emirates ID, visa overstay fine, and government deadline calculators.
- **[GetDepositRescue](https://getdepositrescue.com)** — US state-by-state security deposit return deadline & demand letter tools.
- **[CancelKits](https://cancelkits.com)** — Step-by-step subscription & membership cancellation guides.
- **[CalAI Fitness](https://www.calaifitness.com)** — Free privacy-first nutrition and fitness calculators.
