# Ext-Google-OIDC

Google ログイン(OIDC)と、使っているライブラリ `github.com/coreos/go-oidc/v3`(v3.21.0)・`golang.org/x/oauth2`(v0.37.0)の挙動のメモ。

## ライブラリの選択
OIDC は go-oidc + x/oauth2 で実装する。標準ライブラリだけで書く案(トークンエンドポイントから TLS で直接受け取る ID トークンは、OIDC Core 3.1.3.7 により署名検証を省略できる)もあったが、セキュリティに関わる検証コードを自前で持たないことを優先した。
出典: https://github.com/keng-oh/kiritori/issues/1

## ハマりどころ

### `IDTokenVerifier.Verify` は nonce を検証しない
`oidc.Nonce(n)` を認可 URL に付けても、Verify は `nonce` クレームを確認しない(`IDToken.Nonce` のドキュメントに明記)。`idToken.Nonce` を自分で比較する。
出典: https://github.com/keng-oh/kiritori/issues/1

### Google の `iss` はスキーム無しのことがある
Google の ID トークンは `iss` が `accounts.google.com` になることがある。go-oidc は、検証器の issuer が `https://accounts.google.com` のときに限ってこれを許容する。issuer はこの値にする。
出典: https://github.com/keng-oh/kiritori/issues/1

### 起動時に Google へ通信しない構成
`oidc.NewProvider` は起動時に Discovery(ネットワーク通信)を行う。代わりに次を固定で使えば、起動時の通信は不要になる。鍵は初回の検証時に取得される。
- エンドポイント: `golang.org/x/oauth2/endpoints.Google`(`golang.org/x/oauth2/google` は Cloud のメタデータ関連の依存が増えるので使わない)
- 鍵: `oidc.NewRemoteKeySet(ctx, "https://www.googleapis.com/oauth2/v3/certs")`

出典: https://github.com/keng-oh/kiritori/issues/1

### テストで鍵を差し替える
`oidc.NewVerifier(issuer, &oidc.StaticKeySet{PublicKeys: []crypto.PublicKey{...}}, &oidc.Config{ClientID: ...})` で、テスト内で生成した鍵を渡せる。ID トークンは go-jose(go-oidc の間接依存)で署名して作る。トークンエンドポイントは `httptest.Server` で立てる。
出典: https://github.com/keng-oh/kiritori/issues/1

### PKCE
`oauth2.GenerateVerifier()` で作り、認可 URL に `oauth2.S256ChallengeOption(v)`、Exchange に `oauth2.VerifierOption(v)` を渡す。
出典: https://github.com/keng-oh/kiritori/issues/1

### 本番公開には同意画面の公開が要る
開発中は OAuth 同意画面の「テストユーザー」に登録したアカウントだけがログインできる。一般公開にはプライバシーポリシーの URL とドメインが必要(https://github.com/keng-oh/kiritori/issues/14)。
出典: https://github.com/keng-oh/kiritori/issues/1
