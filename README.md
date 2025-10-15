# BAWR — Balance Adjusted Win Rate
*A Hybrid Efficiency Metric for Evaluating Trading Strategies*

**Author:** SteveMonsway (pseudonym)  
**Contact:** Telegram: @steve_monsway • GitHub: SteveMonsway  
**License:** Custom CC BY-NC (Attribution–NonCommercial) 4.0 — Commercial Permission Required

> This work is licensed under Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0),
> with the additional restriction that any commercial or production use by trading platforms, brokerages,
> exchanges, or financial analytics providers requires explicit written permission from the author.
>
> Personal, educational, or open-source non-commercial use is permitted with clear attribution to
> “SteveMonsway (pseudonym).”

---

## Definition

Let
- \(B_0\): initial balance (before the trade series)  
- \(B_n\): final balance (after the trade series)  
- \(W\): number of winning trades  
- \(L\): number of losing trades  
- \(N = W + L\): total number of trades  
- \(WR = \frac{W}{W+L}\): classic win rate (0..1)  
- \(\lambda \in [0,1]\): weight of the frequency-consistency penalty

**BAWR (in %):**
\[
BAWR(\lambda) = \operatorname{clip}\!\left(
50 + 50\cdot\frac{B_n - B_0}{B_0} \;-\; \lambda\cdot\left|\frac{W}{W+L}-0.5\right|\cdot100,\;0,\;100
\right)
\]

with \(\operatorname{clip}(x,0,100)=\min(100,\max(0,x))\).  
**Breakeven = 50%.** Above/below indicates profit/loss.

---

## Quick Examples

- \(B_0=1000,\;B_n=899,\;W=6,\;L=4,\;\lambda=0\) → \(R=-0.101\) → **BAWR ≈ 44.95%**  
- \(B_0=1000,\;B_n=893.22,\;W=5,\;L=4,\;\lambda=0\) → \(R=-0.10678\) → **BAWR ≈ 44.66%**

---

## Implementations

### Python
```python
def bawr(B0: float, Bn: float, W: int, L: int, lam: float) -> float:
    if B0 <= 0:
        raise ValueError("B0 must be > 0")
    if W < 0 or L < 0:
        raise ValueError("W and L must be >= 0")
    n = W + L
    if n == 0:
        raise ValueError("W+L must be > 0")
    if not (0.0 <= lam <= 1.0):
        raise ValueError("lambda must be in [0,1]")

    R = (Bn - B0) / B0
    WR = W / n
    core = 50.0 + 50.0 * R - lam * abs(WR - 0.5) * 100.0
    return max(0.0, min(100.0, core))
```

### Go
```go
package bawr

import "math"

func BAWR(B0, Bn float64, W, L int, lambda float64) (float64, error) {
	if B0 <= 0 {
		return 0, fmt.Errorf("B0 must be > 0")
	}
	if W < 0 || L < 0 {
		return 0, fmt.Errorf("W and L must be >= 0")
	}
	n := W + L
	if n == 0 {
		return 0, fmt.Errorf("W+L must be > 0")
	}
	if lambda < 0 || lambda > 1 {
		return 0, fmt.Errorf("lambda must be in [0,1]")
	}
	R := (Bn - B0) / B0
	WR := float64(W) / float64(n)
	core := 50.0 + 50.0*R - lambda*math.Abs(WR-0.5)*100.0
	if core < 0 {
		return 0, nil
	}
	if core > 100 {
		return 100, nil
	}
	return core, nil
}
```

### C
```c
#include <math.h>
#include <stdio.h>

double clip(double x, double lo, double hi){ return x < lo ? lo : (x > hi ? hi : x); }

double bawr(double B0, double Bn, int W, int L, double lambda){
    if (B0 <= 0 || W < 0 || L < 0) return NAN;
    int n = W + L;
    if (n == 0 || lambda < 0 || lambda > 1) return NAN;

    double R = (Bn - B0) / B0;
    double WR = (double)W / (double)n;
    double core = 50.0 + 50.0 * R - lambda * fabs(WR - 0.5) * 100.0;
    return clip(core, 0.0, 100.0);
}
```

### C#
```csharp
public static class Bawr
{
    public static double Compute(double B0, double Bn, int W, int L, double lambda)
    {
        if (B0 <= 0) throw new ArgumentException("B0 must be > 0");
        if (W < 0 || L < 0) throw new ArgumentException("W and L must be >= 0");
        int n = W + L;
        if (n == 0) throw new ArgumentException("W+L must be > 0");
        if (lambda < 0 || lambda > 1) throw new ArgumentException("lambda must be in [0,1]");

        double R = (Bn - B0) / B0;
        double WR = (double)W / n;
        double core = 50.0 + 50.0 * R - lambda * Math.Abs(WR - 0.5) * 100.0;
        return Math.Min(100.0, Math.Max(0.0, core));
    }
}
```

### PHP
```php
<?php
function bawr(float $B0, float $Bn, int $W, int $L, float $lambda): float {
    if ($B0 <= 0) { throw new InvalidArgumentException("B0 must be > 0"); }
    if ($W < 0 || $L < 0) { throw new InvalidArgumentException("W and L must be >= 0"); }
    $n = $W + $L;
    if ($n === 0) { throw new InvalidArgumentException("W+L must be > 0"); }
    if ($lambda < 0 || $lambda > 1) { throw new InvalidArgumentException("lambda must be in [0,1]"); }

    $R = ($Bn - $B0) / $B0;
    $WR = $W / $n;
    $core = 50.0 + 50.0 * $R - $lambda * abs($WR - 0.5) * 100.0;
    return max(0.0, min(100.0, $core));
}
```

### JavaScript
```javascript
export function bawr(B0, Bn, W, L, lambda) {
  if (B0 <= 0) throw new Error("B0 must be > 0");
  if (W < 0 || L < 0) throw new Error("W and L must be >= 0");
  const n = W + L;
  if (n === 0) throw new Error("W+L must be > 0");
  if (lambda < 0 || lambda > 1) throw new Error("lambda must be in [0,1]");

  const R = (Bn - B0) / B0;
  const WR = W / n;
  const core = 50 + 50 * R - lambda * Math.abs(WR - 0.5) * 100;
  return Math.min(100, Math.max(0, core));
}
```

### TradingView — Pine Script v6
```pinescript
//@version=6
indicator("BAWR (Balance Adjusted Win Rate)", overlay=false, timeframe="", timeframe_gaps=true)

// Inputs
B0      = input.float(1000.0, "Initial Balance (B0)", minval=0.0000001)
Bn      = input.float(899.0,  "Final Balance (Bn)")
W       = input.int(6, "Winning trades (W)", minval=0)
L       = input.int(4, "Losing trades (L)",  minval=0)
lambda  = input.float(0.0, "Lambda [0..1]", minval=0.0, maxval=1.0)

// Derived
n   = W + L
wr  = n > 0 ? (W / n) : na
R   = (Bn - B0) / B0
core = na(wr) ? na : (50 + 50*R - lambda * math.abs(wr - 0.5) * 100)

// Clip 0..100
bawr = na(core) ? na : math.min(100, math.max(0, core))

plot(bawr, title="BAWR %", linewidth=2)
hline(50, "Breakeven (50%)", color=color.gray, linestyle=hline.style_dotted)
```

---

## Cite
```
SteveMonsway (pseudonym), "Balance Adjusted Win Rate (BAWR): A Hybrid Efficiency Metric for Evaluating Trading Strategies", 2025.
License: Custom CC BY-NC 4.0 — Commercial Permission Required.
```

## License (Summary)
- Personal/educational use with attribution: **Allowed**  
- Open-source non-commercial forks with attribution: **Allowed**  
- Commercial/production use (trading platforms, exchanges, brokers, fintech): **Requires explicit written permission** from the author.
