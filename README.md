# What

<https://cdn.ncaq.net/>のソースです。

HTTPで配布したいものを置きます。

# デプロイ

masterにpushされると、
GitHub Actionsが`public/`をCloudflare R2のバケット`cdn-ncaq-net`へrcloneで同期します。

配信はバケットをカスタムドメインで公開して行われます。
ディレクトリの一覧は返しません。
バケットとリダイレクトの定義は[infra.ncaq.net](https://github.com/ncaq/infra.ncaq.net)の`cloudflare/cdn.tf`にあります。

同期に使うR2のAPIトークンは、
このバケットだけに絞ったObject Read & Writeのものを、
リポジトリのsecretの`R2_ACCESS_KEY_ID`と`R2_SECRET_ACCESS_KEY`に置きます。
