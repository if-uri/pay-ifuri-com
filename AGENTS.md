# AGENTS.md — if-uri/pay-ifuri-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-ifuri-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/ifuri.com/pay-ifuri-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
