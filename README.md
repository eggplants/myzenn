# MyZenn

[![ci](https://github.com/eggplants/myzenn/actions/workflows/ci.yml/badge.svg)](https://github.com/eggplants/myzenn/actions/workflows/ci.yml)

My Zenn Articles

<details><summary>Migration from Qiita</summary>

```bash
gh repo create myzenn --public -y
cd myzenn
npm init --yes
npm install zenn-cli
npx zenn init
git add .gitignore
git add .
git commit -m 'init'
curl -sL https://git.io/JzpCU | tar zxvf -
./zenn-importer qiita -user eggplants -publish -verbose -dir articles
rm zenn-importer
git add articles/* img/
git commit -m 'add: migrate from qiita'
git push --set-upstream origin master ||
git push --set-upstream origin main
```

</details>

## Development

```bash
mise install
mise run init

# Preview at http://localhost:8000
mise run preview
```

## Connect gh repo with Zenn

See: <https://zenn.dev/zenn/articles/connect-to-github>
