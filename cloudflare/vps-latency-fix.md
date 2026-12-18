# Fix VPS response-time spikes with Cloudflare

Moved a site from Vercel to a VPS and now see TLS and data-transfer spikes? Paste this into Claude (or any agent) with the [Cloudflare API MCP](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) connected.

The main win is usually just proxying the site through Cloudflare. TLS then ends at the nearest Cloudflare PoP instead of your VPS. The caching part only touches public pages, and only when your origin says they can be cached.

Fill in `<DOMAIN>` before you paste it.

```
My site <DOMAIN> moved from Vercel to a VPS and North America
response times spike (TLS + data transfer). Use the Cloudflare
API MCP. Show me each change and wait for my OK. Don't change
DNS or SSL, don't purge, don't cache anything user-specific.

1. Report: plan, zone status, SSL mode, and whether the site's
   records are proxied (orange cloud). If any are DNS-only, stop
   and tell me. Proxying is the main fix: TLS then ends at the
   nearest Cloudflare PoP, not my VPS.
2. Turn on Smart Tiered Cache if it's off.
3. List existing Cache Rules / Page Rules first; don't replace them.
   For public HTML pages, tell me to set Cache-Control:
   s-maxage=300 at the origin. Then add a Cache Rule for those
   paths: eligible for cache, edge TTL = bypass_by_default
   (only cache when the origin says so), browser TTL = respect
   origin. Add a separate BYPASS rule for session/auth cookies,
   the Authorization header, /api/* and /admin/*, and put it
   LAST so nothing overrides it.
4. Verify: if you can't run curl, give me the commands. Run each
   URL twice and report cf-cache-status, Age, colo (cf-ray suffix)
   and time_appconnect, and note the colo isn't my NA monitor.
```

## Why it's built this way

- **No 5-minute edge TTL in a Cache Rule.** Free and Pro plans have a higher minimum, so the 5 minutes comes from `s-maxage` at your origin instead.
- **Bypass by default.** If a page sends no cache header, it doesn't get cached. Nobody gets someone else's logged-in page.
- **Bypass rule goes last.** In Cache Rules the last matching rule wins, so the safety rule has to be at the bottom.
- **No cache-warmer Worker.** Cron Workers run wherever Cloudflare has spare capacity, not near your users, so warming that way doesn't really help.
- **It asks before every change.** You see each change before it happens.

Once it's fast, lock it down: [Lock your VPS behind Cloudflare](lock-origin.md) so nobody can skip Cloudflare by hitting your server IP directly.
