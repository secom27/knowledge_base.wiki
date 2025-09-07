# グローバルIP知りたい場合

```sh
curl -sS ipinfo.io | jq -r .ip
```

# パフォーマンス測定

[参考記事](https://dev.classmethod.jp/articles/curl-benchmark/)

```sh
curl -sS -w "code: %{http_code}, speed: %{speed_download}\n" -o /dev/null <SiteURL>
```
