# AI採点の中継サーバー（Cloudflare Workers）

APIキーはこのフォルダにもアプリにも書きません。Cloudflare の「secret」に入れます。

## はじめての設定（パソコンで1回だけ）

```sh
cd gyosei-server
npx wrangler login
npx wrangler kv namespace create LIC        # 出てきた id を wrangler.toml に貼る
npx wrangler secret put ANTHROPIC_API_KEY   # Anthropic Console で作ったキー
npx wrangler secret put ADMIN_TOKEN         # 自分で決めた長い合言葉
npx wrangler secret put STRIPE_SECRET_KEY   # Stripe で売るときだけ（sk_live_...）
npx wrangler deploy
```

最後に出る URL（例 `https://gyosei-ai.xxxx.workers.dev`）を、`gyosei/index.html` の `AI_URL` に入れます。

## 安全のために

- Anthropic Console の **Limits** で、月の上限額（例 30ドル）を必ず決めておく。
  コードが漏れても、1日の回数上限と月の上限額で被害が止まります。
- 1コードあたり1日 `DAILY_LIMIT` 回（はじめは20回）。
- `ALLOWED_ORIGINS` 以外のサイトからは使えません。

## 売り方

### Stripe（自動）
Payment Link の「支払い後」→「ウェブサイトにリダイレクト」に次を入れる：

```
https://gyosei-ai.xxxx.workers.dev/claim?session_id={CHECKOUT_SESSION_ID}
```

払った人にだけ購入コードが表示され、「アプリを開く」を押すとコードが自動で入ります。

### 月額プラン（Stripe の定期支払い）
Stripe で「継続（毎月）」の商品を作り、買い切りと同じように Payment Link の「支払い後」に
`/claim?session_id={CHECKOUT_SESSION_ID}` を入れます。発行されるコードは期限なしで、
6時間ごとに Stripe へ「まだ続いているか」を確かめ、解約されると使えなくなります。

解約は Stripe の「カスタマーポータル」を使います（設定 → Billing → カスタマーポータルを有効にし、
「ログインリンク」を `gyosei/index.html` の `PORTAL_URL` に入れる）。
ポータルでは「期間の終わりに解約」にしておくと、払った月の終わりまで使えます。

### 手で発行（BOOTH・銀行振込など）

```sh
curl -X POST https://gyosei-ai.xxxx.workers.dev/admin/new \
  -H "Authorization: Bearer 合言葉" -H "Content-Type: application/json" \
  -d '{"count":10,"note":"BOOTH 12月分"}'
```

### 返金したとき（コードを止める）

```sh
curl -X POST https://gyosei-ai.xxxx.workers.dev/admin/off \
  -H "Authorization: Bearer 合言葉" -H "Content-Type: application/json" \
  -d '{"code":"ABCD-EFGH-JKLM"}'
```

## 無料お試し

アプリの設定に「1週間ためす（無料）」が出ます。カード登録なしで、7日間・1日5回まで使えます。
同じ通信元からは1日1回まで。止めたいときは `wrangler.toml` の `TRIAL_OFF = "1"` にして `npx wrangler deploy`。

## 無料プランの目安

Cloudflare の無料プランは KV の書き込みが1日1,000回まで（採点1回で1回書き込み）。
1日の採点が全員で1,000回を超えそうになったら、Workers Paid（月5ドル）にします。
