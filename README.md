# Order Alert Lite — n8n workflow (free sample)

A single-file n8n workflow that takes orders from any shop, form or payment tool, writes every
order to Google Sheets, and pings Slack only for the orders a human should look at first.

This is the free sample of the **Order Alert** workflow from the MoaWorks small-business bundle.
It is deliberately small: **5 working nodes, no paid nodes, no AI, no code outside one Code node.**

```
webhook (POST)  →  Normalize & Flag (Code)  →  Google Sheets: append  →  IF needs review?  →  Slack
```

## What it catches

| Flag | When |
| --- | --- |
| `MISSING:order_id` | the payload has no order number |
| `MISSING:total` | the amount is empty or 0 |
| `MISSING:customer` | no name and no email |
| `HIGH_VALUE` | total ≥ 300,000 (edit `HIGH_VALUE_AMOUNT` in the Code node) |

Clean orders are only written to the sheet — no notification. That is the point: the sheet is the
record, Slack is only for exceptions.

## Setup (about 5 minutes)

1. **Import**: n8n → *Workflows* → *Import from File* → `workflows/order-alert-lite.json`.
2. **Sheet**: create a spreadsheet, add a tab named `Orders`, paste the header row from
   `sheet_templates/orders_lite.csv`.
3. **Credentials**: connect Google Sheets (OAuth2) and Slack.
4. **Node settings**: put your spreadsheet ID into `Append to Orders`, your channel ID into
   `Notify Ops` (right-click a channel → *Copy link* → the `C0…` part).
5. **Test** with the Production URL of `Order Webhook`:

```bash
curl -X POST <production-url> \
  -H "Content-Type: application/json" \
  -d '{"order_id":"T-1001","customer_name":"Kim","total":45000,"items":[{"name":"Mug","quantity":2}]}'
```

Expect one row in `Orders` and **no** Slack message. Change `total` to `450000` and you get one row
plus a Slack alert.

## Accepted payloads

- Generic JSON: `{ order_id, customer_name, customer_email, total, currency, items:[{name, quantity}] }`
- Shopify: `{ id, total_price, billing:{first_name,last_name}, line_items:[{title, quantity}] }`
- WooCommerce: `{ number, total, billing:{first_name}, line_items:[{name, quantity}] }`

The webhook answers immediately (response mode: *on received*), so a checkout is never blocked
while Sheets or Slack is slow.

## Tested / not tested

- Imported into **n8n 1.123.108** with no errors.
- The Code node was run against five mock payloads (clean order, missing amount, high-value
  Shopify order, WooCommerce order, missing order id) — flags and normalised fields came out as
  expected.
- **Not tested**: the actual Google Sheets and Slack calls, because they need your own credentials.
  Run the curl test above once after connecting the accounts.

## What the paid bundle adds

<https://kagla.gumroad.com/l/n8n-sme-automation-bundle> — $29, one-time.

- five anomaly checks instead of two (bulk quantity, low stock, negative/refunded totals)
- retries on every external call plus a "report failure" email so a failed run never disappears
- **Invoice & receipt AI classifier**: mail attachment → PDF text → vendor, date, amount, tax,
  category → monthly ledger row; unreadable files land in a `Skipped` tab
- **Support triage**: intent + urgency classification and a Gmail **draft** — nothing is ever
  emailed to a customer automatically
- bilingual (EN/KO) setup guide, prompt library, and four sheet templates

## Licence

MIT — see [LICENSE](LICENSE). Use it in your own business and in client work; do not resell the
file itself as a template pack.

---

## 한국어 요약

주문이 들어오면 구글 시트에 한 줄씩 쌓고, **사람이 봐야 할 주문만** 슬랙으로 알리는 n8n
워크플로입니다. 웹훅 → 정규화/검증(Code) → 구글 시트 추가 → 조건 분기 → 슬랙 알림, 동작 노드
5개입니다.

- 잡는 것: 주문번호 없음 / 금액 없음(0원) / 고객 정보 없음 / 고액(기본 30만 원 이상, Code 노드
  상단 `HIGH_VALUE_AMOUNT`에서 수정)
- 정상 주문은 시트에만 쌓이고 알림은 가지 않습니다. 예외만 사람에게 갑니다.
- 설치: 워크플로 import → `Orders` 탭 만들고 `sheet_templates/orders_lite.csv` 헤더 붙여넣기 →
  Google Sheets·Slack 자격증명 연결 → 시트 ID·채널 ID 입력 → 웹훅 Production URL로 curl 테스트.
- 검증: n8n 1.123.108에 import 성공, Code 노드 목업 5건 실행 확인. 구글·슬랙 실제 호출은 각자
  계정이 필요해 미검증(연결 후 1회 수동 테스트 필요).
