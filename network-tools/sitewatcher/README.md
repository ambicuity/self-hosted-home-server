# SiteWatcher

[SiteWatcher](https://github.com/NikKurkov/sitewatcher) checks website uptime,
response times, TLS certificates, and domain registration expiry.

Run these commands in this directory:

```sh
docker compose up -d --wait
docker compose exec web sitewatcher setup
```

Sign in at http://127.0.0.1:18080. To change the local port, copy
`.env.example` to `.env` and update `SITEWATCHER_PORT`. For remote access,
see the [reverse proxy guide](https://github.com/NikKurkov/sitewatcher/blob/main/docs/usage.en.md).
Keep the `sitewatcher-data` volume when replacing the containers.
