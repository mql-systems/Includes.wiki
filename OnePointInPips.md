## OnePointInPips()

#### Example

```mql5
#include <DS\Include\Functions\MultiMql\OnePointInPips.mqh>

void OnStart()
{
   string symbol = _Symbol;
   int pips = OnePointInPips(symbol);
   Print(symbol,": 1 point == ",pips," pips");
}

```
// EXAMPLE PRINT: *EURUSD: 1 point == 10 pips*