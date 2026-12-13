# PuppeteerPagePool

[![CI](https://github.com/DevInsightForge/puppeteer-page-pool/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/DevInsightForge/puppeteer-page-pool/actions/workflows/ci.yml)
[![Publish](https://github.com/DevInsightForge/puppeteer-page-pool/actions/workflows/publish.yml/badge.svg)](https://github.com/DevInsightForge/puppeteer-page-pool/actions/workflows/publish.yml)
[![NuGet Version](https://img.shields.io/nuget/v/PuppeteerPagePool?logo=nuget)](https://www.nuget.org/packages/PuppeteerPagePool)
[![NuGet Downloads](https://img.shields.io/nuget/dt/PuppeteerPagePool?logo=nuget)](https://www.nuget.org/packages/PuppeteerPagePool)
[![GitHub Stars](https://img.shields.io/github/stars/DevInsightForge/puppeteer-page-pool)](https://github.com/DevInsightForge/puppeteer-page-pool/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/DevInsightForge/puppeteer-page-pool)](https://github.com/DevInsightForge/puppeteer-page-pool/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/DevInsightForge/puppeteer-page-pool)](https://github.com/DevInsightForge/puppeteer-page-pool/issues)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/DevInsightForge/puppeteer-page-pool/main)](https://github.com/DevInsightForge/puppeteer-page-pool/commits/main)
[![License](https://img.shields.io/github/license/DevInsightForge/puppeteer-page-pool)](https://github.com/DevInsightForge/puppeteer-page-pool/blob/main/LICENSE.md)

`PuppeteerPagePool` is a callback-based Chromium page pool for PuppeteerSharp workloads like HTML-to-PDF, screenshots, and repeated server-side rendering.

## Install

```bash
dotnet add package PuppeteerPagePool
```

## Target Frameworks

- `net10.0`

## Core Concepts

- You run rendering work via `IPagePool.ExecuteAsync(...)`.
- The callback receives an `ILeasedPage`.
- `ILeasedPage` is lease-scoped and invalid after callback completion.
- The pool owns page lifecycle (reset, reuse, replacement, shutdown).

## Public API

### `IPagePool`

```csharp
public interface IPagePool : IAsyncDisposable
{
    ValueTask ExecuteAsync(
        Func<ILeasedPage, CancellationToken, ValueTask> operation,
        CancellationToken cancellationToken = default);

    ValueTask<TResult> ExecuteAsync<TResult>(
        Func<ILeasedPage, CancellationToken, ValueTask<TResult>> operation,
        CancellationToken cancellationToken = default);

    ValueTask<PagePoolHealthSnapshot> GetSnapshotAsync(CancellationToken cancellationToken = default);
}
```

### `ILeasedPage`

`ILeasedPage` exposes rendering-focused operations (navigation, content loading, waiting, JS evaluation, PDF, screenshot, headers, cookies, auth, viewport) over a lease-scoped page.

### `PagePoolHealthSnapshot`

Runtime snapshot includes:

- `PoolSize`
- `AvailablePages`
- `LeasedPages`
- `WaitingRequests`
- `BrowserConnected`
- `AcceptingLeases`
- `Uptime`
- `LastHealthCheck`

## Registration (DI)

```csharp
using Microsoft.Extensions.DependencyInjection;
using PuppeteerPagePool;
using PuppeteerPagePool.Abstractions;
using PuppeteerSharp;

var services = new ServiceCollection();

services.AddPuppeteerPagePool(options =>
{
    options.PoolSize = 4;
    options.AcquireTimeout = TimeSpan.FromSeconds(20);
    options.ShutdownTimeout = TimeSpan.FromSeconds(20);
    options.ResetTargetUrl = "about:blank";
    options.LaunchOptions = new LaunchOptions
    {
        Headless = true,
        Timeout = 120_000,
        Args =
        [
            "--disable-dev-shm-usage",
            "--disable-gpu",
            "--no-sandbox"
        ]
    };
});

await using var provider = services.BuildServiceProvider();
var pool = provider.GetRequiredService<IPagePool>();
```

## Non-DI Usage

```csharp
using PuppeteerPagePool;
using PuppeteerPagePool.Abstractions;
using PuppeteerSharp;

await using var pool = await PagePoolFactory.CreateAsync(options =>
{
    options.PoolSize = 4;
    options.ResetTargetUrl = "about:blank";
    options.LaunchOptions = new LaunchOptions
    {
        Headless = true
    };
});
```

## Quick Usage

### PDF

```csharp
var pdf = await pool.ExecuteAsync(async (page, cancellationToken) =>
{
    await page.SetContentAsync("<html><body><h1>Report</h1></body></html>");
    await page.WaitForNetworkIdleAsync();

    return await page.PdfDataAsync(new PdfOptions
    {
        PrintBackground = true
    });
});
```

### Screenshot

```csharp
var image = await pool.ExecuteAsync(async (page, cancellationToken) =>
{
    await page.GoToAsync("https://example.com");
    await page.WaitForNetworkIdleAsync();

    return await page.ScreenshotDataAsync(new ScreenshotOptions
    {
        FullPage = true
    });
});
```

## Configuration (`PagePoolOptions`)

- `PoolName`
- `PoolSize`
- `AcquireTimeout`
- `WarmupOnStartup`
- `ShutdownTimeout`
- `DrainOnShutdown`
- `ResetTargetUrl`
- `ResetNavigationTimeout`
- `ResetWaitConditions`
- `ClearStorageOnReturn`
- `ClearCookiesOnReturn`
- `MaxPageUses`
- `LaunchOptions`
- `ConnectOptions`

Validation rules include:

- `LaunchOptions` and `ConnectOptions` cannot both be set.
- `ResetTargetUrl` must be an absolute URI.
- Timeouts and limits must be positive.

## Browser Boot Behavior

When launching locally:

- Headless mode is always enforced.
- If `LaunchOptions.ExecutablePath` is not set, `PUPPETEER_EXECUTABLE_PATH` is checked.
- If still not found, Chromium is downloaded via `BrowserFetcher`.

When connecting remotely:

- `ConnectOptions` must contain `BrowserWSEndpoint` or `BrowserURL`.
- Give the pool a dedicated Chromium instance. Disposing the pool calls
  PuppeteerSharp's `CloseAsync` on the connected browser, which can also close
  tabs the pool did not create.

For a hosted browser, such as a dedicated
[Cloudbrowser virtual browser](https://cloudbrowser.tv/virtual-browser), pass its
browser-level WebSocket URL into the non-DI factory. Read credential-bearing
URLs from the environment. In version 0.1.3, the DI connection logger includes
the endpoint in its output.

```csharp
using PuppeteerPagePool;
using PuppeteerSharp;

var endpoint = Environment.GetEnvironmentVariable("PAGE_POOL_CDP_URL")
    ?? throw new InvalidOperationException("Set PAGE_POOL_CDP_URL to a dedicated Chromium endpoint.");

await using var pool = await PagePoolFactory.CreateAsync(options =>
{
    options.PoolSize = 1;
    options.ConnectOptions = new ConnectOptions { BrowserWSEndpoint = endpoint };
    options.ResetTargetUrl = "about:blank";
});
```

## Pool Behavior

After successful callback completion, the pool resets the page and returns it to the channel.

A page is replaced when:

- callback throws
- page is closed
- page exceeds `MaxPageUses`
- page preparation/reset fails

If browser disconnects, the pool rebuilds runtime and repopulates pooled pages.

## Exceptions

- `PagePoolAcquireTimeoutException`
- `PagePoolDisposedException`
- `PagePoolUnavailableException`
- `PageOperationException`
- `PagePoolCircuitOpenException`

## Operational Guidance

- Keep callbacks short.
- Return bytes/DTOs from callbacks, not page references.
- Never cache `ILeasedPage` beyond callback scope.
- Prefer a fast reset URL (`about:blank` or internal lightweight route).
- Size `PoolSize` according to workload and host capacity.
