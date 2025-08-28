https://note.com/tamo2918/n/n94b8561fb70c参照
https://zenn.dev/takoyaki3/articles/f181f455ac21f7 こちらのほうがdocker-composeなので推奨

1. 上記推奨urlよりdocker-compose.ymlを構成しつつ、gpuを除去して保存
2. docker compose up -d --build で実行
3. docker exec -it ollama ollama pull gemma3:4bでgemma3をダウンロード

* その他
  * vscodeからollama経由でコード補完: https://zenn.dev/smallstall/articles/53b506d8b82e0d