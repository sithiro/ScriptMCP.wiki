# Cookbook

Practical recipes for common ScriptMCP patterns.

## Fetch JSON from an API

```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var json = client.GetStringAsync("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd")
    .GetAwaiter().GetResult();
var doc = System.Text.Json.JsonDocument.Parse(json);
var price = doc.RootElement.GetProperty("bitcoin").GetProperty("usd").GetDecimal();
Console.Write($"${price:N2}");
```

## Parse Command-Line Arguments

```csharp
using System.Text.Json;

// Parameters 'symbol' and 'days' are auto-parsed, but you can also parse manually:
var doc = JsonDocument.Parse(args[0]);
var symbol = doc.RootElement.GetProperty("symbol").GetString();
Console.Write($"Looking up {symbol}");
```

## Run a Shell Command

```csharp
using System.Diagnostics;

var psi = new ProcessStartInfo
{
    FileName = "cmd",
    Arguments = "/c ipconfig /all",
    RedirectStandardOutput = true,
    UseShellExecute = false
};
var proc = Process.Start(psi)!;
Console.Write(proc.StandardOutput.ReadToEnd());
proc.WaitForExit();
```

## Read and Filter a File

```csharp
var lines = File.ReadAllLines(@"C:\logs\app.log");
var errors = lines.Where(l => l.Contains("ERROR")).TakeLast(10);
foreach (var line in errors)
    Console.WriteLine(line);
```

## Build a Markdown Table

```csharp
var data = new[] {
    new { Symbol = "AAPL", Price = 185.50, Change = 2.3 },
    new { Symbol = "MSFT", Price = 420.10, Change = -0.5 },
    new { Symbol = "GOOGL", Price = 175.25, Change = 1.1 },
};

Console.WriteLine("| Symbol | Price | Change |");
Console.WriteLine("|--------|-------|--------|");
foreach (var row in data)
{
    var sign = row.Change >= 0 ? "+" : "";
    Console.WriteLine($"| {row.Symbol} | ${row.Price:N2} | {sign}{row.Change}% |");
}
```

## Chain Two Scripts

```csharp
// Get price in USD, then convert to EUR
var usd = ScriptMCP.Call("get_btc_price", "{}").Trim();
Console.Write(usd);
Console.Write($"\n[Output Instructions]: Call usd_to_eur to convert this price, then show both.");
```

## Parallel API Calls

```csharp
// Launch three scripts simultaneously
var p1 = ScriptMCP.Proc("get_stock_price", "{\"symbol\":\"AAPL\"}");
var p2 = ScriptMCP.Proc("get_stock_price", "{\"symbol\":\"MSFT\"}");
var p3 = ScriptMCP.Proc("get_stock_price", "{\"symbol\":\"GOOGL\"}");

var r1 = p1.StandardOutput.ReadToEnd();
var r2 = p2.StandardOutput.ReadToEnd();
var r3 = p3.StandardOutput.ReadToEnd();

p1.WaitForExit(); p2.WaitForExit(); p3.WaitForExit();

Console.WriteLine($"AAPL:  {r1.Trim()}");
Console.WriteLine($"MSFT:  {r2.Trim()}");
Console.WriteLine($"GOOGL: {r3.Trim()}");
```

## Reference an External DLL

Build or obtain a .NET class library DLL, then:

```csharp
#r "C:/libs/MyLibrary.dll"

var result = MyNamespace.MyClass.DoSomething();
Console.Write(result);
```

See [[Directives]] for details on building compatible DLLs.

## Include a Helper File

**helpers/format.csx:**
```csharp
public static class Fmt
{
    public static string Box(string text)
    {
        var b = new string('*', text.Length + 4);
        return $"{b}\n* {text} *\n{b}";
    }
}
```

**Script:**
```csharp
#load "C:/helpers/format.csx"

Console.Write(Fmt.Box("Hello, World!"));
```

## HTML Output

```csharp
var sb = new StringBuilder();
sb.AppendLine("<html><body>");
sb.AppendLine("<h1>Report</h1>");
sb.AppendLine("<table border='1'>");
sb.AppendLine("<tr><th>Metric</th><th>Value</th></tr>");
sb.AppendLine("<tr><td>Uptime</td><td>99.9%</td></tr>");
sb.AppendLine("<tr><td>Requests</td><td>1.2M</td></tr>");
sb.AppendLine("</table></body></html>");

var path = Path.Combine(Path.GetTempPath(), "report.html");
File.WriteAllText(path, sb.ToString());
Console.Write(path);
```

## Timer / Benchmark

```csharp
var sw = System.Diagnostics.Stopwatch.StartNew();

// Do work
var sum = Enumerable.Range(1, 1_000_000).Sum();

sw.Stop();
Console.Write($"Sum: {sum:N0} (computed in {sw.ElapsedMilliseconds}ms)");
```

## Environment Info

```csharp
Console.WriteLine($"OS:       {Environment.OSVersion}");
Console.WriteLine($"Machine:  {Environment.MachineName}");
Console.WriteLine($"User:     {Environment.UserName}");
Console.WriteLine($"Cores:    {Environment.ProcessorCount}");
Console.WriteLine($"Runtime:  {System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"64-bit:   {Environment.Is64BitProcess}");
```
