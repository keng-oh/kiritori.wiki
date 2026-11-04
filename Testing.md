# Testing

テストの実行方法と、テストまわりのハマりどころ。

## 実行方法

- `make test`(= `go test ./...`)
- DB 統合テスト(現在は `internal/store` のみ)は、環境変数 `DATABASE_URL` があるときだけ実行される。無いと skip される
  - 開発用 DB: `docker compose up -d` → `set -a; . ./.env; set +a` → `make test`
- 外部ネットワークに依存するテストは無い。server のテストは `fakeResolver` で oEmbed を差し替え、youtube のテストは URL の解析だけを見る

## ハマりどころ

### store のテストは migration を適用していなかった
`internal/store/store_test.go` の `openTest` は、もともと `Open` するだけだった。手元の DB にはアプリの起動時に作られたテーブルがあるので通るが、空の DB(CI のサービスコンテナなど)では `relation "clips" does not exist` で失敗する。#23 で、`openTest` が `Migrate` を呼ぶように変える。
出典: https://github.com/keng-oh/kiritori/issues/23

### CI で DB テストが黙って skip される
`DATABASE_URL` が無いと skip する作りなので、CI の設定を間違えても「全部 ok」に見える。#23 で、`CI` 環境変数があるときは skip せずに失敗させる。
出典: https://github.com/keng-oh/kiritori/issues/23

### goose は既定でロックを掛けない
goose v3 の `Provider` は、`WithSessionLocker` を指定しないとロックせずに migration を適用する。DB を使うテストが複数のパッケージに増えると、`go test ./...` はパッケージを並列に実行するので、同じ DB に同時に migration を適用して競合しうる。対応するまでは、DB テストを 1 パッケージに保つか、`go test -p 1` で実行する。
出典: https://github.com/keng-oh/kiritori/issues/40

### `gofmt -l .` は `.` で始まるディレクトリも走査する
`go vet ./...` / `go test ./...` は `.` や `_` で始まるディレクトリを無視するが、`gofmt` は無視しない。メインのチェックアウトで `gofmt -l .` を実行すると `.claude/worktrees/*` 配下(別ブランチの作業ツリー)まで検査される。gofmt の対象は `git ls-files '*.go'` などで明示的に絞る。
出典: https://github.com/keng-oh/kiritori/issues/42
