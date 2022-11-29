M1 Macユーザーの人は、そのまま`git clone`しても、`Air`が動作しない可能性がある。その際は以下の手順を踏む

1. `go.Dockerfile`の`#ENV GOARCH=amd64`にする 
2. `docker compose build`
3. `docker compose run --rm go go mod tidy`

これで`make run`でAirが動作するか検証していみる
