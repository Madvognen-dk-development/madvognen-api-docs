<!-- Generated from the madvognen.dk code after every release. Do not edit: changes are overwritten. -->

# API reference

34 endpoints. See the [README](README.md) for auth and basics. Machine-readable: [openapi.json](openapi.json).

- [Public](#public) (13)
- [Customer](#customer) (21)

## Public

### `POST /api/auth/forgot-pin`

Request a PIN reset email. Always returns 200 to prevent user enumeration

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `mobil` | string | yes |  |

**Responses:** `200` object {ok} · `429` object {message} · `422`

### `POST /api/auth/login`

Log in with phone number and PIN

Starts a session (cookie) for the first **active** user with this phone whose PIN matches;
phones are not unique. During maintenance, customer logins are refused with 403
`maintenance`. Rate-limited (429).

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `mobil` | string | yes |  |
| `pinkode` | string | yes |  |

**Responses:** `200` object {data} · `403` object {message, reason} · `429` object {message} · `422`

### `POST /api/auth/reset-pin`

Validate a reset token and set a new PIN

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `token` | string | yes |  |
| `pinkode` | string | yes |  |
| `pinkode_confirm` | string | yes |  |

**Responses:** `200` object {ok} · `422` · `429` object {message}

### `GET /api/content/batch`

**Auth:** None

**Responses:** `200` object {data} · `204`

### `GET /api/content/find`

**Auth:** None

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | query | string | no |  |

**Responses:** `200` object {data} · `404` object {error}

### `GET /api/daily-menus/{dailyMenu}`

**Auth:** None

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dailyMenu` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `404`

### `GET /api/institutions`

**Auth:** None

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `type` | query | `"skolemad"` \| `"frokost"` \| `"aftensmad"` \| `"aeldremad"` \| `"event"` | no |  |

**Responses:** `200` object {data} · `422`

### `GET /api/institutions/{institution}/available-dates`

**Auth:** None

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `institution` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `404`

### `GET /api/notification-bubbles`

**Auth:** None

**Responses:** `200` object {data}

### `POST /api/signup/delivery`

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `"Startup"` \| `"CVR"` | yes |  |
| `by` | string | yes |  |
| `postnummer` | string | yes |  |
| `navn` | string | yes |  |
| `koekken` | string | yes |  |
| `email` | string (email) | yes |  |
| `telefon` | string | yes |  |

**Responses:** `200` object {ok} · `429` object {message} · `422`

### `POST /api/signup/school`

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `skole` | string | yes |  |
| `by` | string | yes |  |
| `postnummer` | string | yes |  |
| `navn` | string | yes |  |
| `klasse` | string | yes |  |
| `email` | string (email) | yes |  |

**Responses:** `200` object {ok} · `429` object {message} · `422`

### `GET /api/site-status`

**Auth:** None

**Responses:** `200` object {maintenance, banner, announcement, contact_email, contact_phone, contact_hours, business}

### `POST /api/user/register`

**Auth:** None

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `full_name` | string | yes |  |
| `email` | string (email) | yes |  |
| `phone_number` | string | yes |  |
| `pinkode` | string | yes |  |
| `accepts_terms` | boolean | yes |  |
| `accepts_newsletter` | boolean | no |  |

**Responses:** `201` object {data} or object {data, logged_in, maintenance} · `429` object {message} · `422`

## Customer

### `POST /api/checkout`

Confirm all drafts and pay from the wallet

Confirms **every** draft order on the account in one transaction: deadlines, stock and
balance are re-checked under locks, the wallet is charged per order and each order
becomes `processing`. All or nothing: on any error nothing is charged. Stale drafts
(deadline passed, empty, or tied to something inactive) are cancelled first. The error
`reason` says what blocked checkout: `insufficient_balance` (402), `deadline_passed`,
`out_of_stock`, `menu_inactive`, `product_inactive`, `institution_unavailable`,
`empty_order` (422), `nothing_to_checkout`, `no_dependents` (400), `no_wallet` (409).
503 `feature_disabled` while payments are switched off.

**Auth:** Session: customer (food hosts and admins too)

**Responses:** `409` object {error, reason} · `400` object {error, reason} or object {error, reason} · `422` object {error, reason, order_id} or object {error, reason, order_id} or object {error, reason, order_id} or object {error, reason, order_id} or object {error, reason, order_id} or object {error, reason, order_id, daily_product_id, available} · `402` object {error, reason, required, balance} · `500` object {error, reason} or object {error, reason, message, correlation_id} · `200` object {success, balance, order_ids} · `503` object {error} · `401`

### `GET /api/dependents`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `kitchen_id` | query | string | no |  |

**Responses:** `200` object {data, meta} · `401`

### `POST /api/dependents`

**Auth:** Session: customer (food hosts and admins too)

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `first_name` | string | yes |  |
| `institution_id` | string (uuid) | yes |  |
| `class_name` | string | yes |  |
| `recipient_name` | string or null | no |  |
| `delivery_street` | string or null | no |  |
| `delivery_house_number` | string or null | no |  |
| `delivery_floor_door` | string or null | no |  |
| `delivery_phone` | string or null | no |  |

**Responses:** `201` object {data} · `422` · `401`

### `DELETE /api/dependents/{dependent}`

Delete a recipient

204 when removed. 409 while the recipient still has upcoming orders (status `new`,
`processing` or `in_transit` for today or later): cancel those first.

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string | yes |  |

**Responses:** `204` · `409` object {message, reason} · `404` · `401`

### `PUT /api/dependents/{dependent}`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string | yes |  |

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `first_name` | string | no |  |
| `institution_id` | string (uuid) | no |  |
| `class_name` | string | no |  |
| `institution_confirmed_at` | string or null (date-time) | no |  |
| `confirm_institution` | boolean | no |  |
| `recipient_name` | string or null | no |  |
| `delivery_street` | string or null | no |  |
| `delivery_house_number` | string or null | no |  |
| `delivery_floor_door` | string or null | no |  |
| `delivery_phone` | string or null | no |  |

**Responses:** `200` object {data} · `404` · `422` · `401`

### `GET /api/dependents/{dependent}/available-dates`

Return available ordering dates (with embedded products) for the given
dependent. Ownership is enforced — only the dependent's parent user may
call this endpoint

Replaces the public GET /api/institutions/{id}/available-dates call on the
customer ordering flow. The institution is resolved server-side so the
client never needs to know or pass the institution_id.

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `403` object {message} · `404` · `401`

### `DELETE /api/dependents/{dependent}/draft-order/{dailyMenu}`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |
| `dailyMenu` | path | string (uuid) | yes |  |

**Responses:** `204` · `404` · `403` · `401`

### `GET /api/dependents/{dependent}/draft-order/{dailyMenu}`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |
| `dailyMenu` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `404` · `403` · `401`

### `PUT /api/dependents/{dependent}/draft-order/{dailyMenu}`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |
| `dailyMenu` | path | string (uuid) | yes |  |

**Responses:** `200` string · `422` · `404` · `401` · `403`

### `POST /api/dependents/{dependent}/draft-order/{dailyMenu}/submit`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |
| `dailyMenu` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} or string · `503` object {error} · `404` · `403` · `401`

### `GET /api/dependents/{dependent}/drafts`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `dependent` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `403` · `404` · `401`

### `DELETE /api/draft-orders`

**Auth:** Session: customer (food hosts and admins too)

**Responses:** `200` object {deleted} · `401`

### `GET /api/orders`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `status` | query | `OrderStatus` | no |  |
| `dependent_id` | query | string (uuid) | no |  |

**Responses:** `200` object {data, links, meta} · `403` object {message} · `422` · `401`

### `GET /api/orders/{order}`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `order` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `404` · `401`

### `POST /api/orders/{order}/cancel`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `order` | path | string (uuid) | yes |  |

**Responses:** `200` object {data} · `409` object {error, reason} · `422` object {error, reason} or object {error, reason} · `403` · `404` · `401`

### `POST /api/orders/{order}/pay-direct`

Pay for one order, topping up from the saved card if needed

If the wallet doesn't cover the order, the saved card is charged for the difference
first; then the order is paid from the wallet. No payment page. If the wallet already
covers it, the card isn't charged.

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `order` | path | string (uuid) | yes |  |

**Responses:** `200` object · `429` object {message} · `404` · `401`

### `POST /api/payments/orders/{order}/pay`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `order` | path | string (uuid) | yes |  |

**Responses:** `402` object {error, reason} · `409` object {error, reason, transaction_id} or object {error, reason} or object {error, reason} · `422` object {error, reason} · `400` object {error, reason} · `200` object {status, transaction_id, balance} · `503` object {error} · `403` · `404` · `401`

### `POST /api/payments/topups/session`

**Auth:** Session: customer (food hosts and admins too)

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `amount` | number | yes |  |
| `save_card` | boolean | no |  |

**Responses:** `200` object {payment_id, hosted_url, amount, currency} or string · `502` object {error, reason} · `422` · `503` object {error} or object {error} · `429` object {message} · `401`

### `GET /api/payments/{payment}/confirmation`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `payment` | path | string | yes |  |

**Responses:** `200` object {confirmed, amount, balance, transaction_id} or object {confirmed, balance} or object {confirmed} · `401`

### `GET /api/payments/{payment}/status`

**Auth:** Session: customer (food hosts and admins too)

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `payment` | path | string | yes |  |

**Responses:** `200` object {payment} · `502` object {error} · `422` object {error} or object {error} · `404` object {error} · `503` object {error} · `429` object {message} · `401`

### `POST /api/wallet/quick-topup`

Top up the wallet with the saved card

Charges the card saved at an earlier top-up for `amount` (DKK) and credits the wallet
at once, without a payment page.

**Auth:** Session: customer (food hosts and admins too)

**Body** (`application/json`)

| Field | Type | Required | Description |
|---|---|---|---|
| `amount` | integer | yes |  |

**Responses:** `200` object · `429` object {message} · `422` · `401`
