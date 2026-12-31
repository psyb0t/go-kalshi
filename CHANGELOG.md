# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.20.4, 2026-12-31

- Adds `perpsws.InstrumentType` with `InstrumentTypeFuture` ("future") and `InstrumentTypeSwap` ("swap"), and a `Validate` method that rejects other values.
- `perpsws.MarginExchangeStatusPayloadMsg` gains `InstrumentType`. Its `UnmarshalJSON` now requires `instrument_type`, and `Validate` checks it. Exchange status and trading flags now apply per instrument type.
- `perpsws.MarginTickerPayloadMsg` gains `Time` (`time.Time`). Its `UnmarshalJSON` now requires `time`.
- `perpsws.MarginUserOrderPayloadMsg` gains `CreatedTime`, `LastUpdateTime` and `ExpirationTime` (all `*time.Time`). Its `UnmarshalJSON` now requires `created_time`.
- `perpsws.MarginOrderbookDeltaPayloadMsg` gains `Ts` (`*time.Time`).
- In the `ws` package, `OrderbookDeltaPayloadMsg.Ts`, `TickerPayloadMsg.Time`, `UserOrderPayloadMsg.CreatedTime`, `UserOrderPayloadMsg.LastUpdateTime` and `UserOrderPayloadMsg.ExpirationTime` are no longer marked deprecated. They now carry RFC3339 times with microsecond precision.
- Doc comments: `IncentiveProgram.PaidOut` means all payments were submitted. `IncentiveProgram.PeriodReward` is the pool for the whole period, split into daily pools for liquidity programs that start on or after January 1, 2027 at 12:00 AM ET. The perps exchange status and orderbook delta docs are updated.

## v0.20.3, 2026-12-30

- Doc comments only. `IntraExchangeInstanceTransfer`, `IntraExchangeInstanceTransferWithBody`, `IntraExchangeInstanceTransferWithResponse` and `IntraExchangeInstanceTransferWithBodyWithResponse` now say that eligible self-clearing members can transfer whole cents between Predictions shard 0 and their USD futures settlement balance. The transfer uses the primary account on both sides, with the amount in centicents in multiples of 100.
- The docs no longer say that Predictions and Perps transfers are unavailable to self-clearing members.
- The public API has no signature changes.

## v0.20.2, 2026-12-29

- The client-side batch size limit for RFQ batches rises from 120 to 247. This changes the `validate` tags on `CreateRFQBatchRequest.Children`, `CreateRFQBatchQuoteRequest.Quotes` and `AcceptRFQBatchRequest.MinBids`. Batches of 121 to 247 entries now pass validation.
- The `validate` tag on `CreateRFQBatchChild.SelectedMarkets` now allows at most 8 legs, up from 7. Its doc comment now says "up to 7".
- The public API has no signature changes.

## v0.20.1, 2026-12-29

- The client-side batch size limit for RFQ batches rises from 57 to 120. This changes the `validate` tags on `CreateRFQBatchRequest.Children`, `CreateRFQBatchQuoteRequest.Quotes` and `AcceptRFQBatchRequest.MinBids`. Batches of 58 to 120 entries now pass validation.
- `CreateRFQBatchChild.SelectedMarkets` now accepts at most 7 legs, up from 6.
- Doc comments: `GetRFQBatchesParams.Limit` and `GetRFQBatches` on `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface` say that the first batch on a page is returned in full even if it has more than 100 child RFQs. Later batches are added only while the total stays at or below 100.
- The public API has no signature changes.

## v0.20.0, 2026-12-24

- Breaking: `CreateFCMPositionTransferRequest.PriceCenticents` changes type from `int64` to `*int64` and is now required. Code that assigns a number must pass a pointer. A price of 0 is now sent explicitly instead of being a zero value.
- `CreateFCMPositionTransferRequest.PositionCenticount` now validates a range of -214748364700 to 214748364700. It accepts fractional counts in steps of 0.01 contracts, for example 24746 for 247.46 YES. Margin event contracts take whole contracts only.
- `price_centicents` times `position_centicount` must be a multiple of 10000, so the cash is in whole cents. Otherwise the API returns 400.
- Doc comments: `CreateFCMPositionTransfer` and `CreateFCMPositionTransferWithBody` on `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface` describe the fractional count rule.
- Migration: change `PriceCenticents: 4500` to a pointer to an `int64`.

## v0.19.0, 2026-12-22

- Breaking: the `perpsws.Handler` interface gains `HandleIndicativeOpeningPrice(ctx, MarginIndicativeOpeningPricePayload)` and `HandleAuction(ctx, MarginAuctionPayload)`. Handlers that do not embed `UnimplementedHandler` must add both methods. `UnimplementedHandler` implements both and ignores the messages.
- Adds the perps `indicative_opening_price` and `auction` messages for pre-open opening auctions, with `MessageIndicativeOpeningPrice`, `MessageAuction`, `MarginIndicativeOpeningPricePayload`, `MarginIndicativeOpeningPricePayloadMsg`, `MarginAuctionPayload` and `MarginAuctionPayloadMsg`. `Dispatch` routes both to the handler.
- Adds the `auction` channel: `AuctionAddressTemplate` and `SubscribeCommandPayloadParamsChannelsItemAuction`.
- Adds `DepositTypePoints` ("points") to `DepositType`. `DepositType.Valid` accepts it.
- Doc comments: the `CreateRFQBatch` family documents that a batch can cost more tokens than the Write bucket holds and then gets 403 `rfq_cost_exceeds_limit`. Perps `fill` docs describe opening auction fills.
- Migration: embed `perpsws.UnimplementedHandler` in your handler, or add the two new methods.

## v0.18.6, 2026-12-22

- Doc comments only. The regenerated spec text adds a serial comma before "and" or "or" in lists, for example on `ApiKey.FcmSubtraderId`, `CreateApiKeyRequest.FcmSubtraderId`, `ConcertMarket` and the concert cancellation market request and response types, and on the REST client endpoint docs in `client.gen.go`.
- The same comma edits apply to doc comments in the `ws` and `perpsws` generated files.
- The public API has no changes.

## v0.18.5, 2026-12-17

- Regenerated the generated code (2 files changed, 4 insertions(+), 4 deletions(-)).
- `AmendOrderV2Request.Price`: changed from *FixedPointDollars to string.

## v0.18.4, 2026-12-16

- Adds pre-open support to the perps market lifecycle channel. `MarginMarketLifecycleV2PayloadMsg` gains `IsPreOpen` (`bool`) and `PreOpen` (`*MarginMarketPreOpen`).
- Adds the type `MarginMarketPreOpen` with `StartTsMs` and `EndTsMs`, both `int64` Unix millisecond timestamps for the start and scheduled end of the session. `PreOpen` is present only while `IsPreOpen` is true.
- `MarginMarketLifecycleV2PayloadMsg.UnmarshalJSON` now requires `is_pre_open`, and `Validate` checks `PreOpen` when set.
- Doc comments: `IsDeactivated` is also true while a market waits for its first open or is past its close time. The channel sends nothing on final settlement, so drop a market's `is_deactivated` and `is_pre_open` when `corporate_actions` sends its `final_settlement`.

## v0.18.3, 2026-12-15

- Adds per-leg exit slippage. `StopLossSlippage` and `TakeProfitSlippage` (both `*EventContractExitSlippage`) are added to `EventContractExitTrigger`, `AttachedEventContractExitTrigger` and `SetEventContractExitTriggerRequest`. `stop_loss_slippage` requires `stop_loss_price` and `take_profit_slippage` requires `take_profit_price`.
- `Slippage` on `EventContractExitTrigger` is now marked deprecated. It holds the stop loss's allowance, or the take profit's when there is no stop loss. Use the per-leg fields instead.
- Doc comments: `Slippage` on `AttachedEventContractExitTrigger` sets both legs and is not sent together with the per-leg fields. `EventContractExitSlippage` now describes a single leg's allowance past its trigger price. An omitted value keeps the existing setting, and a new leg takes Kalshi's default.

## v0.18.2, 2026-12-12

- Adds the order group multipliers endpoints. `GET /portfolio/order_group_multipliers` is `GetOrderGroupMultipliers` and `PUT /portfolio/order_group_multipliers` is `UpdateOrderGroupMultiplier`, with `WithBody` and `WithResponse` variants on `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`.
- Adds the types `OrderGroupMultiplier`, `GetOrderGroupMultipliersResponse`, `GetOrderGroupMultipliersParams`, `UpdateOrderGroupMultiplierRequest`, `UpdateOrderGroupMultiplierParams` and `UpdateOrderGroupMultiplierJSONRequestBody`, plus the response wrappers `GetOrderGroupMultipliersResponse2` and `UpdateOrderGroupMultiplierResponse`. A multiplier sets how many contracts each matched contract in a market adds to an order group's rolling total. 0 exempts the market and 1 is the default.
- Adds `NewGetOrderGroupMultipliersRequest`, `NewUpdateOrderGroupMultiplierRequest`, `NewUpdateOrderGroupMultiplierRequestWithBody`, `ParseGetOrderGroupMultipliersResponse2` and `ParseUpdateOrderGroupMultiplierResponse`.
- Code that implements `ClientInterface` or `ClientWithResponsesInterface` itself, such as a mock, must add the new methods.
- The test RSA keys in `client_test.go` and `auth/signer_test.go` are now 3072 bits, to satisfy the security scan. The public API has no change from this.

## v0.18.1, 2026-12-11

- Updated the Go toolchain to 1.26.12 in `go.mod` and `Dockerfile.dev`, which now pins the `golang:1.26.12-trixie` image. Go 1.26.11 had three `net/http` standard library vulnerabilities that `make sec` reported.
- Updated the Go version in the agent skill setup reference to 1.26.12. The public API has no changes.

## v0.18.0, 2026-12-09

- Breaking: `Market.FunctionalStrike` is removed from the REST types. Kalshi dropped the field from the spec.
- Breaking: the command `ID` field is now optional and changes type from `int64` to `*CommandID` on `SubscribeCommandPayload`, `UnsubscribeCommandPayload`, `ListSubscriptionsCommandPayload` and `UpdateSubscriptionCommandPayload`, in both `ws` and `perpsws`. In `ws` the same change applies to `CfbenchmarksUpdateSubscriptionCommandPayload`, `EbattleUpdateSubscriptionCommandPayload` and `PythUpdateSubscriptionCommandPayload`. Code that assigns a number must pass a pointer to a `CommandID`, or omit the field.
- REST response wrappers add typed error bodies. Many gain `JSON403` and `JSON429`, with `GetJSON403` and `GetJSON429` accessors. `CancelAllOrdersResponse`, `CancelOrderV2Response2`, `DeleteOrderGroupResponse`, `GetOrderGroupResponse2`, `ResetOrderGroupResponse` and `TriggerOrderGroupResponse` also gain `JSON400`. `AcceptBlockTradeProposalResponse` and `CancelBlockTradeProposalResponse` also gain `JSON409`.
- `DepositTypeBankTransfer`, `DepositTypeCashVoucher` and `WithdrawalTypeBankTransfer` are added.
- Doc comments: FCM subtrader API keys can now read their own subtrader's data on `GET /fcm/orders`, `GET /fcm/positions`, `GET /fcm/subtraders/event_contract_daily_cap` and the Perps `GET /margin/fcm/subtraders/risk_controls`. Other endpoints stay denied.
- Doc comments: the API usage level list adds `advanced`, `PostOnly` says how a rejected order is reported, `TsMs` is `null` instead of absent on errored orders and cancels, and the market candlesticks docs say the order is not guaranteed. The `Action` and `Side` deprecation date moves to May 28, 2026.
- Updated the README, the agent skill and the `ws` README test examples to drop the `ID: 1` line from `SendSubscribe`, since the field is now optional.

## v0.17.1, 2026-12-08

- Doc comment: the production limit for directly managed API keys per account is now 200, up from 100. This changes the docs on `CreateApiKey`, `CreateApiKeyWithBody`, `GenerateApiKey` and `GenerateApiKeyWithBody` on `Client`, `ClientInterface` and `ClientWithResponsesInterface`, and on the matching `WithResponse` methods on `ClientWithResponses`.

## v0.17.0, 2026-12-07

- `ws` adds the `event_finalized` message, sent once every market in an event has settled: `MessageEventFinalized`, `EventFinalizedPayload` and `EventFinalizedPayloadMsg`. The message has `EventTicker` and `FinalizedTs`, the Unix time in seconds when the event's last market settled.
- Breaking: `ws.Handler` gains `HandleEventFinalized`. Types that implement `Handler` without embedding `UnimplementedHandler` must add it. `UnimplementedHandler` has a no-op version.
- Doc comment: the `MarketLifecycleV2AddressTemplate` channel docs now list event finalization notifications.

## v0.16.1, 2026-12-05

- The REST client adds the quote stats endpoint, `GET /communications/quotes/stats`: `GetQuoteStats` on `Client`, with `GetQuoteStatsWithResponse` on `ClientWithResponses`. `NewGetQuoteStatsRequest` and `ParseGetQuoteStatsResponse2` build and parse the call.
- New REST types: `GetQuoteStatsResponse`, `GetQuoteStatsResponse2` and `QuoteCounts`. `GetQuoteStatsResponse` has `Batch`, `Single` and an optional `LastBurstStartedTs`. `QuoteCounts` has `AcceptedCount`, `ConfirmedCount` and `PenalizedCount`.
- `GetQuoteStats` and `GetQuoteStatsWithResponse` are also added to `ClientInterface` and `ClientWithResponsesInterface`. Custom types that implement these interfaces must add the two methods.

## v0.16.0, 2026-12-03

- Breaking: `AmendOrderV2Request.Price` changes type from `string` to `*FixedPointDollars` and is now optional. Omit it to keep the resting price, which an expiry-only amendment needs. Code that assigns a string must pass a pointer.
- `GetBalanceResponse` adds `PortfolioValueDollars`. `GetBalanceResponse.PortfolioValue` is now marked deprecated.
- `GetPortfolioRestingOrderTotalValueResponse` adds `TotalRestingOrderValueDollars`. `TotalRestingOrderValue` is now marked deprecated.
- `Settlement` adds `RevenueDollars`. `Settlement.Revenue` is now marked deprecated.
- `MultivariateEventCollection` adds `AllowedLegMisses`, the number of legs that may lose while a combo still pays Yes. It is omitted when the collection's rule cannot be read.
- Doc comments: the `ws` `TickerPayloadMsg` fields `VolumeFp`, `OpenInterestFp`, `DollarVolume` and `DollarOpenInterest` now say how they are counted against the REST market values. The `AmendOrderV2Request.ExpirationTime` docs say to omit the price for an expiry-only amendment.

## v0.15.0, 2026-12-02

- The REST client adds the DLP programs endpoint: `GetDlpPrograms` on `Client`, with `GetDlpProgramsWithResponse` on `ClientWithResponses`. `NewGetDlpProgramsRequest` and `ParseGetDlpProgramsResponse2` build and parse the call.
- New REST types: `GetDlpProgramsResponse`, `GetDlpProgramsResponse2`, `DlpBiddingProgram` and `DlpIncentivizedProgram`.
- `Settlement` adds `ValueDollars`, a fixed point dollar string. `Settlement.Value` is now marked deprecated, use `ValueDollars` instead.
- `ws` adds a cover market lifecycle channel: `CoverMarketLifecycleAddressTemplate`, `MessageCoverMarketLifecycle`, `CoverMarketLifecyclePayload`, `CoverMarketLifecyclePayloadMsg`, the enum `CoverMarketLifecyclePayloadMsgEventType` (`Created`, `Activated`, `Deactivated`, `CloseDateUpdated`, `Determined`, `Settled`) and `SubscribeCommandPayloadParamsChannelsItemCoverMarketLifecycle`.
- `ws` adds a milestone update message: `MessageMilestoneUpdated`, `MilestoneUpdatedPayload` and `MilestoneUpdatedPayloadMsg`.
- Breaking: `ClientInterface` gains `GetDlpPrograms` and `ClientWithResponsesInterface` gains `GetDlpProgramsWithResponse`. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.
- Breaking: `ws.Handler` gains `HandleCoverMarketLifecycle` and `HandleMilestoneUpdated`. Types that implement `Handler` without embedding `UnimplementedHandler` must add them. `UnimplementedHandler` has no-op versions.
- Doc comments: the concert cancellation endpoints now say "cover market" instead of "on-request market". The `perpsws` exchange status docs say there is no snapshot and point to the exchange status endpoint.

## v0.14.0, 2026-12-01

- Breaking: in `perpsws`, `MarginTickerPayloadMsg.SettlementMarkPrice` and `MarginTickerPayloadMsg.LiquidationMarkPrice` change type from `*TickerPrice` to the new `*MarginTickerPayloadMsgSettlementMarkPrice` and `*MarginTickerPayloadMsgLiquidationMarkPrice`. Code that assigns these fields to a `*TickerPrice` must change. The new types have the same `Price` and `TsMs` fields.
- Combo markets with allowed leg misses: `Market`, `RFQ`, `CreateQuoteRequest` and `CreateRFQBatchQuoteRequest` add `AllowedLegMisses`. A quote on a combo with a value above 0 must state the same value. The `ws` types `RfqCreatedPayloadMsg` and `RfqBatchCreatedPayloadMsg` add `AllowedLegMisses`, validated as at least 0.
- `CreateQuote` and `CreateRFQBatchQuote` now parse HTTP 409 responses. `CreateQuoteResponse2` adds `JSON409`, `GetJSON409` and `Headers409`, and `CreateRFQBatchQuoteResponse2` adds `Headers409`. Both header types, `CreateQuoteResponse2409Headers` and `CreateRFQBatchQuoteResponse2409Headers`, carry `XRetryAfter` from the `X-Retry-After` header. The new type `CreateQuoteConflict` is an alias of `ErrorResponse` and is now the type of `CreateRFQBatchQuoteResponse2.JSON409`.
- Doc comments: `MultivariateEventCollection.IsOrdered` is marked deprecated and always false. The intra account transfer methods say they also move funds between Predictions and Perps accounts. The ping heartbeat text in `ws` and `perpsws` now counts text and binary messages. The perps ticker channel docs describe `send_initial_snapshot` and the mark price fields.

## v0.13.0, 2026-11-28

- The REST client adds flight disruption market endpoints: `GetFlights`, `GetFlightDisruptionAvailability` and `CreateFlightDisruptionMarket` (also `CreateFlightDisruptionMarketWithBody`), each with a `WithResponse` variant on `ClientWithResponses`. New types: `Flight`, `FlightCover` (`cancelled`, `delayed`, `either`), `FlightCoverEvent`, `FlightDelayBasis` (`arrival`, `departure`), `GetFlightsParams` and the request and response types.
- The REST client adds concert cancellation endpoints: `GetConcerts`, `SearchConcerts`, `GetConcertCancellationAvailability` and `CreateConcertCancellationMarket` (also `CreateConcertCancellationMarketWithBody`), each with a `WithResponse` variant. New types: `Concert`, `ConcertMarket`, `ConcertMetro`, `ConcertCover` (`cancelled`, `postponed`, `either`), `GetConcertsParams`, `SearchConcertsParams` and the request and response types.
- `CreateWeatherPointMarketRequest` adds `EndDate` for windows that cross midnight. `GetWeatherPointAvailabilityResponse` adds `MaxWindowDays` and `MaxWindowHours`.
- `GetPositionsParams` adds `SortBy` with the type `GetPositionsParamsSortBy` and the value `GetPositionsParamsSortByEventTicker`.
- Breaking: `Market.ExpirationTime` is removed because Kalshi's OpenAPI spec 3.38.0 no longer has `expiration_time`. Code that reads it must use `ExpectedExpirationTime` or another field.
- Breaking: `ClientInterface` gains the nine new methods and `ClientWithResponsesInterface` gains the nine matching `WithResponse` methods. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.
- `perpsws` adds an exchange status channel: `ExchangeStatusAddressTemplate`, `MessageExchangeStatus`, `SubscribeCommandPayloadParamsChannelsItemExchangeStatus`, `MarginExchangeStatusPayload` and `MarginExchangeStatusPayloadMsg`. It also adds `SubaccountType` (`SubaccountTypeCross`, `SubaccountTypeIsolated`, `SubaccountTypeManagedIsolated`) as a field on `MarginFillPayloadMsg`, `MarginOrderbookDeltaPayloadMsg` and `MarginUserOrderPayloadMsg`, and the value `LastUpdateReasonSettlementBoundsCancel`.
- Breaking: `perpsws.Handler` gains `HandleExchangeStatus`. Types that implement `Handler` without embedding `UnimplementedHandler` must add it. `UnimplementedHandler` has a no-op version.
- Doc comments: the API key creation endpoints say they are open to every usage tier and that a production account can hold up to 100 directly managed keys. `ExpectedExpirationTime` is documented as never later than `latest_expiration_time`.
- Build: the generation step no longer applies `overlay.yaml`, which targeted the removed `Market.expiration_time` field. `overlay.yaml` is deleted and `config.yaml` and the README no longer mention it.

## v0.12.0, 2026-11-12

- The REST client adds the incentive schedules endpoint: `GetIncentiveSchedules` (`GET /incentive_schedules`) on `Client`, with the `GetIncentiveSchedulesWithResponse` variant on `ClientWithResponses`. `NewGetIncentiveSchedulesRequest` and `ParseGetIncentiveSchedulesResponse2` build and parse the call.
- New REST types: `IncentiveSchedule`, `GetIncentiveSchedulesResponse`, `GetIncentiveSchedulesResponse2` and the enum `IncentiveScheduleIncentiveType` (`IncentiveScheduleIncentiveTypeLiquidity`, `IncentiveScheduleIncentiveTypeVolume`).
- `IncentiveProgram` adds the optional `EventTicker` and `SeriesTicker` fields. `GetIncentiveProgramsParams` adds the matching `EventTicker` and `SeriesTicker` query parameters.
- Breaking: `ClientInterface` gains `GetIncentiveSchedules` and `ClientWithResponsesInterface` gains `GetIncentiveSchedulesWithResponse`. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.
- The Go version moves from 1.26.10 to 1.26.11 in `go.mod`, `Dockerfile.dev` and the setup reference. Go 1.26.11 fixes the `net/http` vulnerability GO-2026-6859, which `make sec` flagged.

## v0.11.0, 2026-11-10

- The REST client adds weather point market endpoints: `CreateWeatherPointMarket` (`POST /weather_point_markets`) and `GetWeatherPointAvailability` (`GET /weather_point_markets/availability`). `CreateWeatherPointMarket` also has a `WithBody` variant, `CreateWeatherPointMarketWithBody`.
- Each new method has a `WithResponse` variant on `ClientWithResponses`: `CreateWeatherPointMarketWithResponse`, `CreateWeatherPointMarketWithBodyWithResponse` and `GetWeatherPointAvailabilityWithResponse`. Matching `NewCreateWeatherPointMarketRequest`, `NewCreateWeatherPointMarketRequestWithBody`, `NewGetWeatherPointAvailabilityRequest`, `ParseCreateWeatherPointMarketResponse2` and `ParseGetWeatherPointAvailabilityResponse2` build and parse the calls.
- New REST types: `CreateWeatherPointMarketRequest` (also `CreateWeatherPointMarketJSONRequestBody`), `CreateWeatherPointMarketResponse`, `CreateWeatherPointMarketResponse2`, `GetWeatherPointAvailabilityResponse`, `GetWeatherPointAvailabilityResponse2`, `WeatherPointDomain` and `WeatherPointVariableAvailability`.
- New enums: `WeatherPointVariable` (`WeatherPointVariableMaxTemp`, `WeatherPointVariableMinTemp`, `WeatherPointVariablePrecipHours`, `WeatherPointVariablePrecipTotal`) and `CreateWeatherPointMarketRequestStrikeType` with the values `greater`, `less` and `between`.
- Breaking: `ClientInterface` gains `CreateWeatherPointMarket`, `CreateWeatherPointMarketWithBody` and `GetWeatherPointAvailability`, and `ClientWithResponsesInterface` gains the three matching `WithResponse` methods. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.

## v0.10.0, 2026-11-10

- Breaking: `ws.Handler` gains `HandleEbattleScores`, `HandleEbattleScoresMatchlist` and `HandleSubscribedMatchesResponse`. Types that implement `Handler` without embedding `UnimplementedHandler` must add them. `UnimplementedHandler` has no-op versions.
- Breaking: the value of `ws.MessageSubscribedIndicesResponse` changes from "ok" to "subscribedIndicesResponse". Code that matches on the old string must switch to the constant.
- `ws` adds an eBattle scores channel: `EbattleScoresAddressTemplate`, `SubscribeCommandPayloadParamsChannelsItemEbattleScores`, `MessageEbattleScores`, `MessageEbattleScoresMatchlist`, and the payload types `EbattleScoresPayload`, `EbattleScoresPayloadMsg`, `EbattleScoresMatchlistPayload` and `EbattleScoresMatchlistPayloadMsg`.
- `ws` adds the eBattle subscription update command: `(*Client).SendEbattleUpdateSubscription`, `MessageEbattleUpdateSubscriptionCommand`, `EbattleUpdateSubscriptionCommandPayload`, `EbattleUpdateSubscriptionCommandPayloadParams` and the action type `EbattleUpdateSubscriptionCommandPayloadParamsAction` with its `Matchlist`, `SubscribeMatches` and `UnsubscribeMatches` values.
- `ws` adds the response to that command: `MessageSubscribedMatchesResponse`, `SubscribedMatchesResponsePayload` and `SubscribedMatchesResponsePayloadMsg`.
- `CreateRFQResponse2` adds the `JSON429` field and the `GetJSON429` method. Creating an RFQ over the limit of 100 open RFQs returns 429 with code `open_rfq_limit_exceeded`, and retrying does not help until some RFQs close or expire.
- Doc comments: `CreateRFQ` and `CreateRFQWithBody` say an RFQ on a market that is not open returns 400 with code `rfq_market_not_open`.
- Doc comments: `GetBalanceResponse.BalanceBreakdown` now says it covers every exchange index, summed across subaccounts, including zero balances, and ignores `subaccount` and `exchange_index`. The `GetBalance` docs point to `GetSubaccountBalances` for per-subaccount balances.
- Doc comment: the `GetSubaccountBalances` docs say it returns only existing subaccount and exchange index pairs, including zero balances.

## v0.9.2, 2026-11-06

- `ApiKey` adds the optional `KeyType` field (`key_type`, `*ApiKeyType`). It holds the signing algorithm of the key, for RSA and Ed25519 keys including existing ones, and is omitted when the algorithm is unknown.
- The REST spec moves to version 3.36.0.
- Doc comments: `AcceptBlockTradeProposalRequest.Subaccount` and `SubtraderId` now say the side can be booked onto any of the caller's subaccounts, even one the proposal did not name, and that omitting both keeps the proposal's. The `AcceptBlockTradeProposal` docs say a side that has already accepted may accept again to move subaccounts until the trade executes.
- Doc comments: `GetPositions`, `GetPositionsParams.CountFilter` and `GetPositionsParams.SettlementStatus` now say unsettled positions include closed markets awaiting settlement, that `settlement_status` filters settlement state and not trading status, and that `count_filter=position` returns non-zero net holdings.
- Doc comment: the `GetSettlements` docs say resource-bound MCP OAuth tokens may read the owner's settlements with `read::mcp_portfolio`.

## v0.9.1, 2026-11-05

- The REST client adds block trade proposal endpoints: `CancelBlockTradeProposal` (`DELETE /communications/block-trade-proposals/{block_trade_proposal_id}`, only the proposer can cancel) and `RejectBlockTradeProposal` (`POST /communications/block-trade-proposals/{block_trade_proposal_id}/reject`).
- Each new method has a `WithResponse` variant on `ClientWithResponses`, plus matching `NewCancelBlockTradeProposalRequest`, `NewRejectBlockTradeProposalRequest`, `ParseCancelBlockTradeProposalResponse` and `ParseRejectBlockTradeProposalResponse` functions, and the `CancelBlockTradeProposalResponse` and `RejectBlockTradeProposalResponse` types. `RejectBlockTradeProposalResponse` also has a `JSON409` field.
- `ClientInterface` and `ClientWithResponsesInterface` gain the four new methods. Custom types that implement these interfaces must add them.
- Doc comments: `BlockTradeProposal.Status` now lists the values pending, executed, cancelled and rejected. The `perpsws.MarginMarketLifecycleV2PayloadMsg` `IsDeactivated` comment now says trading is paused when the market is halted or outside its trading hours.

## v0.9.0, 2026-11-04

- Breaking: the `MarketMarketType` constants `MarketMarketTypeBinary` and `MarketMarketTypeScalar` are renamed to `MarketMarketTypeMarketMarketTypeBinary` and `MarketMarketTypeMarketMarketTypeScalar`. The values stay "binary" and "scalar". Callers must switch to the new names.
- `SettlementMarketResult` adds the `SettlementMarketResultEmpty` constant (empty string), and `SettlementMarketResult.Valid` now accepts it.
- Doc comments: `GetQuotes` now describes the sort order when `rfq_id` is set. The `AcceptRFQQuote` docs say another maker's quote at the same price can fill. The deprecated `AcceptQuote` docs are shortened.
- Doc comment: the `ws.RfqCreatedPayloadMsg` `RfqBatchID` comment now says an unchanged bid keeps its time priority only within 30 seconds.

## v0.8.1, 2026-11-03

- `MarketPosition` adds the `NettingEnabled` field (`netting_enabled`), which says whether netting applies to the position's event. The subaccount's first order in the event sets it.

## v0.8.0, 2026-11-03

- `perpsws.MarginTradePayloadMsg` adds the `IsBlockTrade` field (`is_block_trade`), which is true when the trade was matched off book as a block trade.
- Breaking: `MarginTradePayloadMsg.UnmarshalJSON` now requires the `is_block_trade` key. A trade message without it returns an error, for example in recorded fixtures or test payloads.
- Doc comments only: `Market.NoSubTitle` and `ws.LifecycleAdditionalMetadata.NoSubTitle` are now marked deprecated. Use `yes_sub_title` instead. The two are equal on every market created since September 2024.

## v0.7.0, 2026-11-01

- Breaking: the REST fields `EventLiveData.Details`, `LiveData.Details` and `Milestone.Details` change type from `map[string]interface{}` to `json.RawMessage`. Callers that index the map must call `json.Unmarshal` on the raw bytes first.
- Breaking: `Market.CustomStrike` changes type from `*map[string]interface{}` to `json.RawMessage`. It is still omitted when empty. Check `len(CustomStrike) > 0` instead of comparing to `nil`, and unmarshal it to read the values.

## v0.6.0, 2026-10-29

- The REST client adds position exit trigger (take-profit and stop-loss bracket) endpoints: `GetEventContractExitTriggers` (`GET /portfolio/positions/{ticker}/exit_trigger`), `SetEventContractExitTrigger` (`PUT`) and `DeleteEventContractExitTrigger` (`DELETE`). `SetEventContractExitTrigger` also has a `WithBody` variant.
- The REST client adds `CreateOrderWithExitTrigger` and `CreateOrderWithExitTriggerWithBody` (`POST /portfolio/events/orders/with_exit_trigger`). Each of the five methods has a `WithResponse` variant on `ClientWithResponses`, plus matching `New...Request` and `Parse...Response` functions.
- New REST types: `EventContractExitTrigger`, `AttachedEventContractExitTrigger`, `EventContractExitSlippage`, `SetEventContractExitTriggerRequest`, `GetEventContractExitTriggersParams`, `SetEventContractExitTriggerParams`, `DeleteEventContractExitTriggerParams`, and the enums `EventContractExitTriggerKind`, `EventContractExitTriggerSide`, `EventContractExitTriggerStatus`, `EventContractExitTriggerTriggeredLeg` and `EventContractExitSlippageUnit` (`bps` or `cents`).
- Breaking: `ClientInterface` gains the six exit trigger methods above and `ClientWithResponsesInterface` gains the six matching `WithResponse` methods. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.
- `ws` and `perpsws` add an optional `UpdateIntervalMs` field to `SubscribeCommandPayloadParams`, with the type `SubscribeCommandPayloadParamsUpdateIntervalMs` and values `0` (real time, the default), `100` and `1000` for conflated updates. Set it on the first `subscribe`. A repeated `subscribe` with a different interval returns error code 11.
- `ws` and `perpsws` add the error code `ErrorResponsePayloadMsgCode29`.

## v0.5.2, 2026-10-28

- Doc comment only, no behavior change: the `ID` field comment on `perpsws.MarginCorporateAction` now says "Corporate action id" instead of "Corporate action notice id".

## v0.5.1, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.5.0, 2026-10-27

- The REST client adds the credit history endpoint `GET /portfolio/credit_history`: `GetCreditHistory` and `GetCreditHistoryWithResponse`, plus `NewGetCreditHistoryRequest` and `ParseGetCreditHistoryResponse2`. It returns the member's credits, newest first. `min_ts` is inclusive and `max_ts` is exclusive, and both filter on credit creation time.
- New REST types: `CreditHistory` (fields `AmountDollars`, `CreatedTime`, `CreditId`, `Reason`, `Status`, `Type`), `CreditHistoryStatus` (values `CreditHistoryStatusApplied`, `CreditHistoryStatusFailed`, `CreditHistoryStatusPending` and `CreditHistoryStatusUnknown`), `GetCreditHistoryParams`, `GetCreditHistoryResponse` and `GetCreditHistoryResponse2`.
- Breaking: `ClientInterface` gains `GetCreditHistory` and `ClientWithResponsesInterface` gains `GetCreditHistoryWithResponse`. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.

## v0.4.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.4.0, 2026-10-26

- Breaking: `ws.BatchCommunicationsAddressTemplate` is removed. The spec no longer has a separate `batch_communications` channel. RFQ batch events now come on the `communications` channel, so code that subscribes with this constant must use `CommunicationsAddressTemplate`.
- Breaking: `perpsws.Handler` now requires a `HandleMarketLifecycleV2` method. Types that implement `Handler` without embedding `UnimplementedHandler` must add it. `UnimplementedHandler` has a no-op version.
- `perpsws` adds a market lifecycle V2 channel: `MarketLifecycleV2AddressTemplate`, `SubscribeCommandPayloadParamsChannelsItemMarketLifecycleV2`, `MessageMarketLifecycleV2`, and the payload types `MarginMarketLifecycleV2Payload`, `MarginMarketLifecycleV2PayloadMsg` and `MarginMarketLifecycleV2PayloadMsgEventType` (values `MarginMarketLifecycleV2PayloadMsgEventTypeActivated` and `MarginMarketLifecycleV2PayloadMsgEventTypeDeactivated`).
- `RFQ` gains an optional `RfqBatchId` field. It holds the batch an RFQ is a child of. A child can be quoted like a single RFQ, and its best quote counts toward the batch's.
- `ws.RfqCreatedPayloadMsg` and `ws.RfqDeletedPayloadMsg` gain an optional `RfqBatchID` field.
- Doc comments: the `ws` `UserFilter` comment now says `self` also filters RFQ batch events. The `QuoteExecuted` batch ID comment and the creator ID comments describe quotes on child RFQs. The `CreateRFQBatch` and `CreateRFQBatchWithBody` docs say makers see each child as an ordinary RFQ.
- The REST spec moves to version 3.35.0.

## v0.3.2, 2026-10-25

- `CreateRFQBatchChild` has two new optional fields: `ContractsFp` (`*FixedPointCount`) and `TargetCostDollars` (`FixedPointDollars`). Each child of an RFQ batch can now carry its own size. Every child must still be sized the same way, by contracts or by target cost.
- `CreateRFQBatchRequest.TargetCostDollars` now acts as a default for children that set no size of their own. The `TargetCostExcludesFees` comment now says it is valid when the children are sized by target cost.
- `CreateRFQBatch` and `CreateRFQBatchWithBody` docs now say nothing trades unless every child can fill in full, and that the batch closes partially executed in the rare case that filling one child cancels a maker order another child needed.
- The transfer method docs now say subaccount-restricted API keys can only transfer between `event_contract` exchange indices, with `source_subaccount` and `destination_subaccount` both set to the key's subaccount.

## v0.3.1, 2026-10-23

- Doc comments only, no behavior change and no exported API change.
- RFQ batch docs: `CreateRFQBatchChild.RestRemainder` now says it must be false because a batch executes as one fill-or-kill. The `SubtraderId` comment notes FCM members cannot create RFQ batches yet.
- RFQ batch docs: the `CloseReason` and `RFQBatchQuoteStatus` comments now say `partially_executed` happens only in the rare case that filling one child cancelled a maker order another child needed. The `ws` batch execution payload comments and the RFQ batch channel notes say the children execute together, every child trades or none does.
- `GetBalance` and its variants now document that an API key restricted to a subaccount gets only that subaccount's balances across exchange indices.
- The `EventTicker` parameter comment now says the maximum is 100 instead of 10, and that events with no markets return no orders.
- Reworded the `CreateRFQBatch` and `ConfirmRFQBatchQuote` method comments, and the `ws` notification comments for RFQ batch execution.

## v0.3.0, 2026-10-21

- The REST client adds RFQ batch endpoints: `CreateRFQBatch`, `GetRFQBatches`, `GetRFQBatch`, `DeleteRFQBatch`, `AcceptRFQBatch`, `GetRFQBatchBestQuotes`, `GetRFQBatchQuotes`, `CreateRFQBatchQuote`, `DeleteRFQBatchQuote` and `ConfirmRFQBatchQuote`. Each has a `WithBody` variant where it takes a body and a `WithResponse` variant on `ClientWithResponses`, plus matching `New...Request` and `Parse...Response2` functions.
- New REST types: `RFQBatch`, `RFQBatchStatus`, `RFQBatchQuote`, `RFQBatchQuoteStatus`, `RFQBatchQuoteEntry`, `RFQBatchBestQuote`, `RFQBatchBestQuotes`, `RFQBatchAcceptLimit`, `CreateRFQBatchRequest`, `CreateRFQBatchChild`, `CreateRFQBatchQuoteRequest`, `AcceptRFQBatchRequest`, `GetRFQBatchesParams`, `RfqBatchIdPath` and `BatchQuoteIdPath`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain the RFQ batch methods above. Code that implements either interface, for example a mock, must add them. `Client` and `ClientWithResponses` already have them.
- `ws` adds seven RFQ batch channel messages: `MessageRfqBatchCreated`, `MessageRfqBatchDeleted`, `MessageRfqBatchExecuted`, `MessageRfqBatchBestQuotes`, `MessageBatchQuoteCreated`, `MessageBatchQuoteAccepted` and `MessageBatchQuoteExecuted`, with payload types such as `RfqBatchCreatedPayload` and `BatchQuoteAcceptedPayload`, and the `BatchCommunicationsAddressTemplate` constant.
- Breaking: `ws.Handler` now requires `HandleRfqBatchCreated`, `HandleRfqBatchDeleted`, `HandleRfqBatchExecuted`, `HandleRfqBatchBestQuotes`, `HandleBatchQuoteCreated`, `HandleBatchQuoteAccepted` and `HandleBatchQuoteExecuted`. Types that implement `Handler` without embedding `UnimplementedHandler` must add them. `UnimplementedHandler` has no-op versions.
- `ws.OrderbookSnapshotPayloadMsg` and `ws.OrderbookDeltaPayloadMsg` gain a `Clock` field. `ws.QuoteExecutedPayloadMsg` gains `RfqBatchID`.
- The minimum Go version moves from 1.26.9 to 1.26.10 in `go.mod`, the dev image and the setup reference, to pick up the `crypto/x509` fix for GO-2026-6809.
- The `orderbook_snapshot.json` test fixture now includes `clock`, which the updated spec requires.

## v0.2.1, 2026-10-20

- Doc comments only, no behavior change: the `pyth_value` channel docs on `PythValueAddressTemplate`, `MessagePythValue` and `Handler.HandlePythValue` now say the channel also streams Treasury yields. The channel's table lists the new symbols `InterestRate.US2Y`, `InterestRate.US5Y`, `InterestRate.US10Y` and `InterestRate.US30Y`, which are included in `["all"]` subscriptions or can be requested individually.
- The `PythValuePayloadMsg.ValueUsd` comment now says that for Treasury yield symbols the value is a percent, so `"4.25000000"` means 4.25%. The field name and type are unchanged.
- The `TickerPayloadMsg.Time` comment notes the timestamp is truncated to milliseconds.

## v0.2.0, 2026-10-19

- `IntraExchangeInstanceTransfer.ClientTransferId` field added. It holds the client-supplied transfer ID from when the transfer was created, omitted if none was provided.
- `IntraExchangeInstanceTransferResponse2.JSON409` field and `GetJSON409` method added, and `ParseIntraExchangeInstanceTransferResponse2` now decodes HTTP 409 into them as a `*ConflictError`. This is the response when a transfer request reuses a `ClientTransferId` that the same source exchange instance and shard already accepted: no new transfer is created, and the existing `transfer_id` is the one already assigned.
- `perpsws` adds a corporate actions channel: the `CorporateActionsAddressTemplate` constant, the `SubscribeCommandPayloadParamsChannelsItemCorporateActions` channel value, the `MessageCorporateActionsDelta` message name, and the payload types `MarginCorporateActionsDeltaPayload`, `MarginCorporateActionsDeltaPayloadMsg`, `MarginCorporateAction`, `MarginCorporateActionType` (values `MarginCorporateActionTypeStockSplit`, `MarginCorporateActionTypeFinalSettlement`, `MarginCorporateActionTypeTickerChange`), `MarginCorporateActionSplitTerms`, `MarginCorporateActionFinalSettlementTerms` and `MarginCorporateActionTickerChangeTerms`. It streams stock splits, final settlements and ticker changes applied to margin markets.
- Breaking: `perpsws.Handler` now requires a `HandleCorporateActionsDelta` method. Any type that implements `Handler` directly, without embedding `UnimplementedHandler`, no longer satisfies the interface and must add this method. `UnimplementedHandler` gets a no-op `HandleCorporateActionsDelta`, so code that embeds it is unaffected.
- Doc comments only, no behavior change: `Milestone.Details` and the `GetLiveDatas`, `GetLiveDataByMilestone`, `GetMilestones` and `GetMilestone` methods now explain that a milestone's own `details.status` lags the live game state, and that `live_data.details.status` from the live data endpoints is the more current source. The `IntraExchangeInstanceTransferRequest.ClientTransferId` comment documents the 409 retry behavior above. The `LastUpdateReason` comment and the WS `CreatedTime`, `LastUpdateTime` and `ExpirationTime` comments are reworded; the latter three note the timestamps are truncated to milliseconds.

## v0.1.4, 2026-10-17

- `perpsws` adds the exported `MarketID` type, an alias for `string`. `OkResponsePayloadMsg.MarketIds` now has type `[]MarketID` instead of `[]string`; code written against `[]string` still compiles and runs the same.
- The `Subaccount` parameter comment on `GetBalanceParams`, `CancelOrderV2Params`, `AmendOrderV2Params`, `DecreaseOrderV2Params`, `DeleteOrderGroupParams`, `UpdateOrderGroupLimitParams`, `ResetOrderGroupParams`, `TriggerOrderGroupParams`, `GetOrderQueuePositionsParams`, `GetPositionsParams` and `GetHistoricalPositionsParams` now explains that subaccount-restricted API keys default to their locked subaccount and must omit the parameter or pass that same subaccount.
- In `perpsws`, the `ID` field comment on the command and response payloads (for example `SubscribeCommandPayload`, `OkResponsePayload`, `ErrorResponsePayload`) now explains that the client generates the ID, that IDs should count up from 1, and that an ID of 0 is treated the same as no ID.
- The `Sid` field comment across the `perpsws` payloads now says it identifies the channel, and the `Seq` field comment now says to check it to confirm no messages were missed.
- `UnsubscribeCommandPayloadParams.Sids`, `OkResponsePayloadMsg.MarketTickers`, `ListSubscriptionsResponsePayload.Msg` and `ListSubscriptionsResponsePayloadMsgItem.Channel` each get a new doc comment describing the field.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The setup reference lists the `HandleMarketLifecycleV2`, `HandleCfbenchmarksValue5Hz` and `HandleCfbenchmarks5HzIndexList` handlers and the error for unsupported key types.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- Added the `go-kalshi` agent skill. The README's new Agent integrations section has the install commands for Claude Code, Codex and ClawHub.

## v0.1.0, 2026-10-16

- Added `kalshi` (repo root, `github.com/psyb0t/go-kalshi`), a REST client generated with oapi-codegen from Kalshi's OpenAPI document (spec version 3.34.0).
- Added `kalshiws`, a market data WebSocket client generated with gen-asyncapi from Kalshi's AsyncAPI document (spec version 2.0.0): typed commands, a `Handler` per push and response type, strict decoding, and a gorilla/websocket transport through `gorillaws.Dial`.
- Added `kalshiperpsws`, the same for Kalshi's perps WebSocket document (spec version 2.0.0).
- Added `kalshiauth`, which signs REST requests and the WebSocket handshake with an RSA-PSS or Ed25519 API key.
- `make generate` downloads the current specs from docs.kalshi.com and regenerates the three packages. The specs are not committed.
