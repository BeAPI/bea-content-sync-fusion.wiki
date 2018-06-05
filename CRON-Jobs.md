```
for url in $(php70 ~/public_html/tools/wp-cli.phar site list --field=url --url="NETWORK_URL"); do php70 ~/public_html/tools/wp-cli.phar content-sync-fusion queue pull --url=$url ; done
```

You must replace NETWORK_URL by a real value.