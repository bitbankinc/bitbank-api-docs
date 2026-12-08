# CHANGELOG for Bitbank's API (2026-12-04)

## 2026-12-04
* Added a POST /user/spot/cancel_order_request endpoint to
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2026-11-20
* Updated docs
  * `pairs.md`

---
## 2026-10-30
* Clarified that `side` in the public/stream transactions API is the taker's side, in
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`

---
## 2026-09-09
* Fixed descriptions of the unconfirmed deposits / deposit originators APIs in
  * `rest-api.md`

---
## 2026-09-08
* Added `locked_amount` to GET /user/margin/positions and documented `notice` and `positions` fields in more detail in
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2026-08-28
* Fixed incorrect error code numbers and clarified descriptions in
  * `errors.md`
  * `errors_JP.md`
* Added 50088 error code in
  * `errors.md`
  * `errors_JP.md`

---
## 2026-06-08
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2026-02-18
* Updated docs
  * `public-api.md`
  * `public-api_JP.md`
* Added 60020 error code in
  * `errors.md`
  * `errors_JP.md`

---
## 2025-12-23
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2025-12-22
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2025-09-19
* Updated docs
  * `pairs.md`
  * `assets.md`

---
## 2025-08-14
* Updated docs
  * `pairs.md`
  * `assets.md`

---
## 2025-07-14
* Fixed sample CURL in
  * `rest-api.md`
  * `rest-api_JP.md`
* Added 20019 error code in
  * `errors.md`
  * `errors_JP.md`

---
## 2025-07-07
* Added a GET /user/margin/status endpoint to
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2025-06-10
* Updated docs
  * `private-stream.md`
  * `private-stream_JP.md`

---
## 2025-05-13
* Updated docs
  * `pairs.md`
  * `assets.md`

---
## 2025-04-17
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2025-04-01
* Added new docs
  * `private-stream.md`
  * `private-stream_JP.md`
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2025-03-04
* Updated docs
  * `pairs.md`
  * `assets.md`

---
## 2025-02-03
* Updated docs
  * `pairs.md`
  * `networks.md`
  * `assets.md`

---
## 2025-01-16
* Updated docs
  * `errors.md`
  * `errors_JP.md`

---
## 2024-12-24
* Updated docs
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2024-12-11
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2024-11-21
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2024-11-11
* Updated docs
  * `rest-api.md`
  * `rest-api_JP.md`
  * `errors.md`
  * `errors_JP.md`

---
## 2024-09-05
* Added new pairs to
  * `pairs.md`
  * `assets.md`

## 2024-08-28
* Updated docs
  * `assets.md`
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`
  * `rest-api.md`
  * `rest-api_JP.md`

## 2024-08-22
* Updated error codes
  * `errors.md`
  * `errors_JP.md`
* Updated private REST API docs
  * `rest-api.md`
  * `rest-api_JP.md`

## 2024-05-08
* Updated private REST API docs
  * `rest-api.md`
  * `rest-api_JP.md`

## 2024-05-02
* Updated private REST API docs
  * `rest-api.md`
  * `rest-api_JP.md`

## 2024-04-23
* Updated error codes
  * `errors.md`
  * `errors_JP.md`
* Updated private REST API docs
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2024-02-08
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-12-14
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-11-17
* Add new endpoint, room `circuit_break_info`
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`
* Cross buy/sell condition can occur
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`
* Market order and post only option are restricted in `CIRCUIT_BREAK` mode
  * `rest-api.md`
  * `rest-api_JP.md`
* Add over/under responses to depth API
  * `public-api.md`
  * `public-api_JP.md`
  * `public-stream.md`
  * `public-stream_JP.md`

---
## 2023-11-08
* Added new docs
  * `networks.md`
* Added network fields to
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2023-10-23
* Added new pairs to
  * `pairs.md`
  * `assets.md`
* Updated error code.
  * `errors.md`.
* Fixed curl sample code of withdrawal request.
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-10-03
* Added address to GET /user/deposit_history response
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-09-07
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-07-14
* Updated error codes.
  * `errors.md`.
  * `errors_JP.md`.

---
## 2023-06-20
* Clarified about the count limitation of order_ids of cancel_orders.
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-06-15
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-06-09
* Added error code 50038 to `errors.md` and `errors_JP.md`

---
## 2023-05-09
* Add a new caveat about getting order's info to
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-04-27
* Fixed discrepancies between docs and reality
  * `public-api.md`
  * `public-api_JP.md`
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-04-20
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-04-10
* New Pair statuses: GET /spot/pairs in `rest-api.md` and `rest-api_JP.md`
  * stop_market_order
  * stop_stop_order
  * stop_stop_limit_order
  * stop_buy_order
  * stop_sell_order

---
## 2023-04-03
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-03-13
* Added an error code 60017 to `errors.md` and `errors_JP.md`

---
## 2023-03-08
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-02-08
* Fixed type of tx_id in deposit history response
  * `rest-api.md`
  * `rest-api_JP.md`

---
## 2023-02-03
* Some modifications to `rest-api.md` and `rest-api_JP.md`:
  * BREAKING: the type of `amount` and `fee` property in the response of withdrawal request has changed from `number` to `string`.
  * Fixed withdrawal request response.

---
## 2023-02-01
* Some modifications to `rest-api.md` and `rest-api_JP.md`:
  * Added deposit and withdrawal history API
  * Fixed a typo, a wrong description, and aligned toc level.

---
## 2023-01-25
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2023-01-11
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-12-15
* Added description about REST API rate limit
* Added sequenceId, applying instruction and caveats about depth to Public Stream

---
## 2022-12-07
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-12-01
* Added an error code 50037 to `errors.md` and `errors_JP.md`

---
## 2022-11-10
* Auto disconnection is abolished

---
## 2022-11-09
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-10-03
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-09-29
* Added new error codes to
  * `errors.md`.
  * `errors_JP.md`.

---
## 2022-09-26
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-09-15
* Termination of Crypto Pairs with BTC, excluding BTC/JPY

---
## 2022-08-08
* Socket.io version up from v2 to v4

---
## 2022-08-03
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-06-21
* Added new pairs to
  * `pairs.md`
  * `assets.md`

---
## 2022-04-26
* Added new docs
  * `pairs.md`
  * `assets.md`
* Fixed docs according to the above
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2022-04-26
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2022-03-29
* Added new pairs to
  * `errors.md`.
  * `errors_JP.md`.

---
## 2022-03-14
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2022-02-07
* Added some error codes to `errors.md` and `errors_JP.md`.
* Fixed a typo in `rest-api_JP.md`.

---
## 2022-01-25
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2021-12-03
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2021-10-05
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2021-09-27
* Added parameters and fields about Stop order to
  * `rest-api.md`.
  * `rest-api_JP.md`.
* Added some Stop order error codes to `errors.md` and `errors_JP.md`

---
## 2021-07-13
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.

---
## 2021-07-01
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2021-05-21
* Added a field to public-api and public-stream
  * open (response only)

---
## 2021-04-02
* fix style

---
## 2021-04-01
* Added some fields to rest-api
  * post_only (request and response)
  * expire_at (response only)
* Added some new error codes to `errors.md` and `errors_JP.md`

---
## 2021-03-17
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2021-01-27
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2020-12-25
* Added missing 1month for candle-type of candlestick to `public-api.md` and `public-api_JP.md`

---
## 2020-12-23
* Added `count` limitation of "Fetch trade history" endpoint to `rest-api.md` and `rest-api_JP.md` ([#19](https://github.com/bitbankinc/bitbank-api-docs/issues/19))

---
## 2020-11-20
* Added some missing error codes to `errors.md`

---
## 2020-09-16
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2020-05-24
* Added new pairs to
  * `public-api.md`.
  * `public-api_JP.md`.
  * `public-stream.md`.
  * `public-stream_JP.md`.
  * `rest-api.md`.
  * `rest-api_JP.md`.

---
## 2020-02-17
* Fix ([#10](https://github.com/bitbankinc/bitbank-api-docs/issues/10))
* Added candlestick params additional info to `public-api.md`.

---
## 2019-10-24
* Remove `realtime-api.md`
  * Realtime API, PubNub was abolished.
  * Use public-stream instead.

---
## 2019-10-18
* Added new error codes to `errors.md`.
### Rest API
* New order status: REJECTED
  * The conditions to become REJECTED are as follows.
    * Market order (FOK) does not match the conditions and not fulfilled.
    * Limit order quantity is excessive for the order book.
* Changes to order behavior
  * The order execution condition for a market order is changed to FOK (Fill or Kill).
    * FOK (Fill or Kill) is an order execution condition that rejects (cancels)  order if all ordered quantities are not filled.
    * Order may become invalid if an excessive quantity is placed against the order book.
* New Exchange status: GET /spot/status
  * HALT
    * All order and cancel request suspended.
* New Pair statuses: GET /spot/pairs
  * is_enabled
  * stop_order
  * stop_order_and_cancel

---
## 2019-10-03
* Added wscat sample code to `public-stream.md`.

---
## 2019-10-02
* Added curl sample code to `rest-api.md`.

---
## 2019-10-01
* Added Realtime API documentation to `realtime-api.md`.

---
## 2019-09-27
* Added first version.
