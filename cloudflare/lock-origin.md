# Lock your VPS behind Cloudflare

Putting Cloudflare in front isn't enough on its own. If your VPS still answers on its public IP, anyone who finds that IP skips Cloudflare completely: no WAF, no cache, no rate limits. Scanners find origin IPs all the time.

This is the full setup I use. Cloudflare is the only front door, the server only talks to Cloudflare, and only the paths my site actually has get through. Everything else gets blocked at the edge before it costs me anything.

## The layers

| Layer | What it does | Where |
|---|---|---|
| 1. Proxy + strict TLS | All traffic goes through Cloudflare, encrypted end to end | Cloudflare + web server |
| 2. Firewall: Cloudflare IPs only | The server drops 443 from anyone who isn't Cloudflare. Port 80 is closed | Server + cloud provider |
| 3. Authenticated Origin Pulls | Even Cloudflare IPs need **your own** client cert, so other people's Cloudflare zones can't reach you | Cloudflare + web server |
| 4. Known hosts only | Requests for unknown hostnames or the bare IP get the TLS handshake refused | Web server |
| 5. Known paths + methods only | Anything not on your list is blocked at the edge | Cloudflare WAF |
| 6. Rate limits | Slows down brute force on login/API | Cloudflare WAF |
| 7. Same allowlist at origin | Defence in depth if an edge rule is ever wrong or skipped | Web server |
| 8. Lock down SSH | Keys only, not open to the world | Server + cloud provider |

If you can, use **Cloudflare Tunnel** (`cloudflared`) instead of layers 2 and 3. The server makes an outbound connection to Cloudflare and needs **no inbound web ports**. Tunnel doesn't close the ports you already have open, though. You still have to stop the public listeners and close 80/443 in the host firewall and the cloud firewall once the tunnel works. AOP doesn't apply to tunnelled hostnames, so leave it off for those.

## Before you start

- **Don't lock yourself out.** Make a non-root sudo user, log in with a key, and test it in a second terminal before you touch SSH settings or the firewall. Know how to reach your provider's web console in case you get it wrong.
- **Do it in this order.** Origin cert installed and working → Full (strict). AOP cert presented and checked → then require it. Edge rules tested → then origin rules. The prompt below follows this order.
- **Docker bypasses ufw.** Published ports (`-p 443:443`) go around ufw. Either bind containers to `127.0.0.1` behind a host reverse proxy, or filter in Docker's own chain: `DOCKER-USER` on the iptables backend, or your own hooked chain if Docker runs on native nftables. Check which backend you have first.
- **Your cloud provider has its own firewall** (Oracle security lists, AWS security groups, Hetzner firewall). Lock that one too, and check *every* list or group attached to the server. A broad allow anywhere cancels out your strict one.
- **Cloudflare's IP list changes.** Pull it from https://www.cloudflare.com/ips-v4 and https://www.cloudflare.com/ips-v6 on a schedule. Keep the ranges in an ipset or nft set and have the refresh swap **only that set**. Never flush the whole firewall or run `ufw reset` from cron, because that wipes your SSH allow. Check both downloads look sane and keep the last good list if one fails. Keep the same list in sync in the host firewall, the cloud firewall and the web server's trusted-proxy setting.
- **Don't forget IPv6.** If the server has a public IPv6 address, it needs the same rules. IPv6 is a separate table.
- **Cloudflare IPs alone aren't proof it's your traffic.** Every Cloudflare customer, and every Worker, comes from those same IPs. That's why layer 3 (your own AOP cert) matters. Until it's on, anyone on Cloudflare can reach your origin and set any `CF-Connecting-IP` they like.

## The prompt

Paste this into Claude (or any agent) with the [Cloudflare API MCP](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) connected. The MCP handles the Cloudflare side. For the server side it gives you the commands to run, because the MCP has no shell on your box.

Fill in the `<...>` parts first.

```
Lock my site <DOMAIN> so Cloudflare is the only way in. Origin is
a VPS at <ORIGIN_IPV4> / <ORIGIN_IPV6 or none> running
<nginx|Caddy|other>, <with|without> Docker. Cloud firewall:
<Oracle|AWS|Hetzner|none>.
Use the Cloudflare API MCP for Cloudflare changes. For server
changes, give me exact commands to run; you can't run them.
Show every change, wait for my OK, and give a rollback for each.
Never touch SSH or firewall rules before I confirm a non-root
key login works in a second terminal.

0. ACCOUNT: check the Cloudflare account has hardware-key or app
   2FA and that I use scoped API tokens, not the Global API Key.
   Turn on DNSSEC (tell me the DS record for my registrar) and
   HSTS once HTTPS works everywhere.

1. AUDIT (read only): plan, zone status, SSL mode, min TLS,
   Always Use HTTPS, which records are proxied, WAF custom rules,
   Skip rules, IP Access allow rules (zone and account), rate
   limit rules, URL rewrites, Bot Fight Mode, URL normalization,
   and whether Authenticated Origin Pulls is on. Flag anything
   that would let traffic skip the rules I'm about to add.
   Change nothing.

2. EDGE TLS: first install a Cloudflare Origin CA cert on the
   origin and test it. Don't serve a public-CA cert there:
   scanners match the cert to the IP and find your origin. Then: proxy
   only the HTTP(S) names the site serves (never mail, SSH or
   panel names), and flag any grey-cloud A/AAAA or SPF ip4:/ip6:
   that points at this box, since those leak the origin IP. Then SSL Full (strict), Always Use HTTPS on,
   min TLS 1.2, URL normalization on (incoming and to origin).

3. SSH: commands for a non-root sudo user, key-only login, no
   root login, and SSH allowed only from <MY_IP or VPN range>
   in both the host and cloud firewall. Tell me to test in a
   second terminal before going on.

4. FIREWALL: in ONE change, in this order: accept established/
   related, loopback, SSH from my range, ICMP fragmentation-needed
   and ICMPv6 packet-too-big (dropping these breaks TLS), then 443
   from a Cloudflare ipset/nft set (ips-v4 and ips-v6), then
   default drop. Close port 80 (HTTP->HTTPS
   redirect happens at Cloudflare). Same for IPv6. Daily refresh script swaps ONLY the
   Cloudflare set, never flushes rules, validates downloads and
   keeps the last good list on failure. If I use Docker, prefer
   binding containers to 127.0.0.1. Otherwise check iptables vs
   nftables backend; on iptables INSERT at the head of DOCKER-USER
   (appended rules sit after RETURN and never match), return
   established/related, and drop only NEW inbound to published
   ports, IPv4 and IPv6. Give me the matching rules for my cloud firewall,
   including the same SSH allow, and tell me to check every
   attached list/group.

5. AUTHENTICATED ORIGIN PULLS: leave GLOBAL AOP off; its cert is
   shared by every Cloudflare account. Upload my own client cert
   at zone level (per-hostname only if names need different
   certs). On every TLS server block, require a client cert and
   trust ONLY my private CA; remove Cloudflare's AOP CA from the
   trust store. This is separate from the Origin CA server cert. Step one: have Cloudflare present the cert and
   confirm it arrives. Step two: make the web server require and
   verify it.

6. KNOWN HOSTS ONLY: web-server config so only my real hostnames
   are served; the bare IP and unknown Host/SNI get the handshake
   refused or the connection closed. Restore the visitor IP from
   CF-Connecting-IP, trusted only from Cloudflare's ranges.

7. KNOWN PATHS + METHODS: ONE WAF custom rule, action Block:
     not starts_with(path, "/cdn-cgi/")
     and (not PATH_OK or not METHOD_OK)
   PATH_OK = exact matches for files and pages, plus directory
   prefixes WITH a trailing slash: <e.g. "/" "/about"
   "/robots.txt" "/sitemap.xml" "/favicon.ico" prefixes
   "/blog/" "/assets/" "/_astro/" "/.well-known/">.
   METHOD_OK = method in {<"GET" "HEAD" "POST">}.
   Also block edge ports other than 80/443
   (not cf.edge.server_port in {80 443}); Cloudflare listens on
   others like 8443 and 2053 by default.
   Before deploying: if my plan has the Log action, run it in Log
   first. If not, pull the paths and methods real visitors used
   from Cloudflare analytics and my origin logs, show me what the
   rule would block, and only then deploy. After deploying, watch
   Security Events and tell me what got blocked.

8. RATE LIMIT: one rule on <LOGIN/API PATH>. Tell me my plan's
   limits (Free: one rule, path match only, counted per IP per
   data centre, 10-second window). Don't turn on Bot Fight Mode by
   default: it covers the whole zone, custom rules can't skip it,
   and it challenges curl, webhooks, API clients and monitors.
   Run step 10 first, then let me decide.

9. ORIGIN ALLOWLIST: the same path and method allowlist in the
   web server, 404 for other paths and 405 for other methods.

10. VERIFY: give me tests and what each should show:
    - curl https://<DOMAIN>/              -> 200
    - curl https://<DOMAIN>/.env          -> 403 from Cloudflare
    - curl -X DELETE https://<DOMAIN>/    -> 403
    - curl -k https://<ORIGIN_IPV4>/      -> timeout or refused
    - same for [<ORIGIN_IPV6>] if I have one
    - curl --resolve <DOMAIN>:443:<ORIGIN_IPV4> https://<DOMAIN>/
                                          -> timeout or refused
    - curl http://<ORIGIN_IPV4>/          -> timeout or refused
    - on the server: curl --resolve <DOMAIN>:443:127.0.0.1
      https://<DOMAIN>/ with no client cert -> handshake fails
      (proves AOP is enforced)
    - optional: from a second Cloudflare account, a proxied name
      or Worker pointed at my origin -> TLS fails
    From a machine outside my SSH range, scan all TCP ports on
    every public IPv4/IPv6 address: everything filtered or
    closed. From my own IP, only 22 should be open.

Rules: don't purge cache, don't change DNS records beyond turning
on proxying, scoped permissions only. Don't delete or reorder
existing rules unless I approve the exact change.
```

## Things that bite

- **The path allowlist will break something you forgot.** Webhooks, `/.well-known/` (ACME, security.txt), API callbacks, health checks, preview URLs. Look at what real visitors actually request before you switch it on, and watch Security Events after.
- **Prefixes need the trailing slash.** `starts_with(path, "/blog")` also matches `/blog-admin`. Use `"/blog/"`, and list `/blog` on its own if you need it.
- **Bot Fight Mode can't be skipped by your own rules.** It will challenge your own curl tests, webhooks and monitors. Test before turning it on, or use Super Bot Fight Mode on a paid plan.
- **Log mode is Enterprise only.** On other plans you can't dry-run a custom rule, so build the allowlist from real traffic first and have a one-click rollback ready. Free Security Events are sampled, so they won't show every block.
- **Free plan limits.** 5 WAF custom rules and 1 rate limit rule. Keep the whole path + method allowlist in a single rule, and keep it above any Skip rule.
- **Keep origin port 80 closed.** Client certs only exist on TLS, so an open port 80 skips AOP for every Cloudflare tenant. That's also why HTTP-01 for Let's Encrypt is out. Use a Cloudflare Origin CA cert or DNS-01 instead.
- **Your real IP still leaks other ways.** Old DNS history, grey-cloud records on the same box, SPF `ip4:`/`ip6:` entries, email headers if mail runs there, and outbound requests from your server. If the IP has been public before, consider a new one once you're locked down.
- **Monitoring that hits the origin directly** will start failing. Point it at the Cloudflare hostname instead.

## What others add on top

I checked how other people lock this down. These are the extras I'd add:

- **Protect the Cloudflare account itself.** Hardware-key 2FA, scoped API tokens, never the Global API Key. If the account falls, none of the rest matters.
- **No public cert on the origin.** Internet scanners record which cert each IP serves. If your origin serves a Let's Encrypt cert for your domain, they can link the two. Use a Cloudflare Origin CA cert.
- **Change the origin IP after you lock down, not before.** DNS history sites already have the old IP. Change it only once the firewall is live, and keep the new one out of DNS.
- **fail2ban and origin rate limits stop working behind Cloudflare.** Every request arrives from a Cloudflare IP, so a local ban hits a shared edge or does nothing. Key on the real visitor IP, or do the banning at the edge.
- **Leave Pseudo IPv4 off** unless your app can't handle IPv6. It swaps the visitor's IP for a fake one, which breaks bans and rate limits.
- **Admin pages behind Cloudflare Access**, and check the Access token at the origin, not just that the header is there.
- **Get SSH off the internet entirely.** Tailscale, WireGuard or Cloudflare Access for SSH, then no inbound port 22 at all.
- **Bind apps to localhost.** An app on `:3000` isn't covered by the proxy. Only the reverse proxy should listen publicly.
- **Automatic security updates** (`unattended-upgrades` on Ubuntu/Debian).

Spot something missing or wrong? Open an issue or PR.
