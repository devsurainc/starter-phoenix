# Phoenix starter for Devsura

A small Phoenix app, ready to deploy on [Devsura](https://devsura.com). It listens on port 8080 and has a Dockerfile and a `sura.toml`.

## Deploy

Pick **Phoenix** under "Start from" when you create an app on Devsura, or:

```sh
git clone https://github.com/devsurainc/starter-phoenix my-app
cd my-app
sura deploy
```

Connect the repo to your app (its Config tab) and every push deploys.

Set `SECRET_KEY_BASE` as a secret on the app (`mix phx.gen.secret` makes one); until then sessions end whenever the app restarts. The app's addresses come from `DEVSURA_HOSTNAME` and `DEVSURA_HOSTNAMES`, which Devsura sets.

## Run it locally

```sh
mix setup && mix phx.server
```

Then open http://localhost:4000.
