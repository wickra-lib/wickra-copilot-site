# C#

Idiomatic .NET over the C ABI. Construct a `Copilot` from a JSON spec, then drive it
with `Command(json) -> json`.

```bash
dotnet add package Wickra.Copilot
```

```csharp
using Wickra.Copilot;

var spec = """
{"symbols":["BTCUSDT"],"lookback":2,
 "facts":["price_move","liquidation_cluster","funding_flip"]}
""";

using var copilot = new Copilot(spec);
var response = copilot.Command("""
{"cmd":"build_context","feeds":{"BTCUSDT":{"symbol":"BTCUSDT","candles":[
  {"ts":1,"open":100,"high":100,"low":100,"close":100,"volume":1},
  {"ts":2,"open":94,"high":94,"low":94,"close":94,"volume":1}]}}}
""");
Console.WriteLine(response); // "BTCUSDT dropped -6.00% over the last 2 bars."
```

Targets .NET 8. The binding is the deterministic fact core only.

## More

- [NuGet](https://www.nuget.org/packages/Wickra.Copilot)
- [Source & examples](https://github.com/wickra-lib/wickra-copilot/tree/main/examples/csharp)
