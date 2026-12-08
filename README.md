# HttpDownloader

A small reusable C# helper that extends the .NET `WebClient` class to download web pages as decoded HTML. Library targets **.NET Standard 2.0**.

## What it is

`HttpDownloader` derives from `System.Net.WebClient` + adds a `GetPageHtml()` method. It sends a request to a page URL + returns the page HTML. Core helpers add browser-style request headers + cookie support + **gzip + deflate** decompression + encoding detection + charset re-encoding + trimming.

## What it demonstrates

- Subclassing the .NET `WebClient` base class to build a purpose-built HTTP page downloader.
- Retrieving web pages correctly: headers, cookies, compressed responses, encoding + charset.

## Build

```bash
dotnet build HttpDownloader.sln
```

Requires a .NET SDK. Builds the `HttpDownloader` library (+ `HttpDownloader.Demo`).

## Usage

```csharp
using HttpDownloader;

var downloader = new HttpDownloader("https://example.com");
string html = downloader.GetPageHtml();
Console.WriteLine(html.Length);   // length of returned HTML
```

**Cookies:** use `new HttpDownloader(new CookieContainer(), url);`.

## Demo

`HttpDownloader.Demo` prints `GetPageHtml()` output. Run:

```bash
cd HttpDownloader.Demo
dotnet run
```

**Note:** `HttpDownloader.Demo` targets **`net8.0`**; on current SDKs run `dotnet run`. The shipped `.NET Standard` library runs on any modern .NET. If your SDK is older, retarget the demo + verify with `dotnet build`. 
