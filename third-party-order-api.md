# Third-party Order API

fish-market is not an order system. It reads orders from an external order
provider, performs Xianyu-side delivery, then reports the result back.

Any service that implements this protocol can use fish-market for automatic
delivery.

## Ownership

- External provider owns orders, order status, search, import, edit, and delete.
- fish-market owns Xianyu account access, Xianyu order enrichment, message
  sending, delivery confirmation, and delivery logs.
- fish-market may cache Xianyu order details, but the cache is not the source of
  truth.

## Auth

Requests from fish-market to the provider use:

```http
Authorization: Bearer <provider_token>
Content-Type: application/json
```

The provider should reject unknown tokens with `401`.

## Provider Endpoints

### List pending orders

fish-market calls this endpoint to fetch work.

```http
GET /fish-market/orders/pending?limit=50&cursor=<cursor>
```

Response:

```json
{
  "orders": [
    {
      "external_order_id": "ord_123",
      "xianyu_order_id": "123456789012345",
      "xianyu_account_id": "cookie_abc",
      "item_id": "987654321",
      "buyer_id": "2200000000000",
      "quantity": 1,
      "delivery_mode": "full_delivery",
      "delivery_payload": {
        "text": "delivery content"
      }
    }
  ],
  "next_cursor": null
}
```

Required fields:

- `external_order_id`: provider-side primary key.
- `xianyu_account_id`: fish-market account/cookie id.
- `delivery_mode`: `status_only` or `full_delivery`.

At least one of these must be present:

- `xianyu_order_id`
- `item_id` and `buyer_id`

Optional fields:

- `item_id`, `buyer_id`, `quantity`: fish-market uses them directly when present.
- `delivery_payload.text`: content to send when the provider supplies delivery
  content.
- `delivery_payload.image_url`: image to send.
- `delivery_payload.items`: multiple delivery messages or images.

If `item_id`, `buyer_id`, or `quantity` is missing, fish-market may use
`xianyu_order_id` to fetch Xianyu order details.

### Get one order

fish-market calls this when it only has an external id.

```http
GET /fish-market/orders/{external_order_id}
```

Response body is one order object with the same shape as the items in
`/fish-market/orders/pending`.

### Report delivery result

fish-market calls this exactly once per delivery attempt.

```http
POST /fish-market/orders/{external_order_id}/delivery-result
```

Request:

```json
{
  "attempt_id": "fm_20260704_123456",
  "success": true,
  "status": "completed",
  "xianyu_order_id": "123456789012345",
  "message": "delivery completed",
  "delivery_note": "sent 1 text message and confirmed shipment",
  "error_code": null,
  "error_detail": null
}
```

`status` values:

- `completed`: delivery succeeded.
- `failed`: delivery failed and can be retried by the provider.
- `skipped`: fish-market did not run delivery, for example missing fields.

The provider should make this endpoint idempotent by `attempt_id`.

## fish-market Delivery Behavior

For each pending order fish-market should:

1. Validate `xianyu_account_id` belongs to an enabled Xianyu account.
2. Fill missing Xianyu fields from `xianyu_order_id` when possible.
3. Run `status_only` or `full_delivery`.
4. Store a local delivery attempt log.
5. Call `delivery-result`.

Local order rows, if kept, are only Xianyu detail cache or delivery logs.
