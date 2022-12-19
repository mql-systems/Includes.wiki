## OnePipInPoints()

#### Example

```mql5
#include <DS\Include\Functions\MultiMql\OnePipInPoints.mqh>

void OnStart()
{
   string symbol = _Symbol;
   int points = OnePipInPoints(symbol);
   Print(symbol,": 1 pip == ",points," points");
}

```
// EXAMPLE PRINT: *EURUSD: 1 pip == 10 points*