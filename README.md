# hostorapms.com

Since 1 Dec 2026 **hostorapms.com** only sends its visitors to **https://www.hostorapms.com/**, the company site, which
the HOSTORA platform's live environment serves (HostoraPMS repo, `src/Website/hostora-com`). GitHub Pages still serves
this domain from the `main` branch, because GoDaddy cannot point a bare domain at the AWS load balancer.

- `index.html`: an instant redirect to https://www.hostorapms.com/, keeping the query and the `#section`. It carries a
  canonical link, and a meta refresh for clients without JavaScript. `404.html` is the same page, so any address on
  the domain lands on the site's home page. A browser that still holds www's old address (GitHub Pages) is sent back
  here by GitHub's www → bare-domain redirect; after two tries within half a minute the page stops and shows the link
  instead of bouncing.
- `CNAME`: the custom domain. GitHub Pages needs it; do not remove it.
- The coming-soon page's artwork (`hostora-coming-soon.png` / `.webp`, `icon.png`, `og.jpg`) is no longer used. It
  stays for the day the page is wanted back; the page itself is in this repo's history (commit bac34f8).

DNS at GoDaddy: four `A` records for `@` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) point
here. `www` is a CNAME to the AWS load balancer (since 1 Dec 2026), as are `app`, `demo`, `test` and `testweb`; none of
them is part of this site.
