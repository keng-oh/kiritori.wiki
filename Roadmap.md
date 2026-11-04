# Roadmap

## ビジョン

YouTube 動画の好きな場面を時間指定で切り取り、リンク一つで共有できるようにする。
動画は保存せず、公式の埋め込みプレーヤーで再生する。

共有だけでなく、ランキングや検索から面白い場面に出会える場にする。
将来は Twitch Clip にも広げ、配信の名場面を残して共有する場所にする。

## 現在のフェーズ

**一般公開に向けた MVP。**
テーマ 1〜5 を完了し、一般公開できたら次のフェーズ(テーマ 6 以降の拡張)へ進む。

## テーマ(順序つき)

1. [アカウントとクリップ管理](https://github.com/keng-oh/kiritori/issues/31) — Google ログインを土台に、自分のクリップを編集・削除・一覧できるようにする
2. [品質と本番基盤](https://github.com/keng-oh/kiritori/issues/32) — CI・E2E・アクセシビリティ、本番デプロイ・バックアップ・監視
3. [発見(一覧・ランキング・検索)](https://github.com/keng-oh/kiritori/issues/33) — 再生カウント、トップページのランキング、検索、元動画ごとの一覧、SEO
4. [不正利用対策とセキュリティ](https://github.com/keng-oh/kiritori/issues/34) — レート制限、Turnstile、セキュリティヘッダ
5. [運用とモデレーション](https://github.com/keng-oh/kiritori/issues/35) — 掃除ジョブ、通報・管理者機能、規約、元動画が使えなくなったときの扱い、ログ・エラーページ

   ── ここまでで一般公開(MVP 完了)──

6. [Twitch Clip 対応](https://github.com/keng-oh/kiritori/issues/36) — Twitch Clip の取り込みと、YouTube のクリップとの混在表示

## やらないこと

- 動画の保存・ダウンロード・再エンコード(再生は公式埋め込みのみ)
- 60 秒を超えるクリップ、小数秒の指定(最長 60 秒、整数秒に固定)
- Google 以外のログイン

## 技術方針・制約

- Go(標準ライブラリ中心)+ PostgreSQL
- Redis などの追加ミドルウェアは導入しない。計測してボトルネックが出てから検討する
- 画面は SSR(`html/template`)+ 少量の JS
- 本番は単一バイナリ + systemd。起動時に migration を自動適用する
- 動画ソースは `clips.platform` / `source_id` で抽象化する(Twitch Clip 対応に備える)

## 改訂履歴

- 2026-11-04: 初版を作成(issue-roadmap で、ビジョン・フェーズ・6 テーマ・やらないこと・技術方針を決定)
