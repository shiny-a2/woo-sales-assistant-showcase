# Changelog

All notable changes to this public showcase are documented here. The showcase
describes the safety architecture of a private system; it contains no source,
prompts, credentials, or customer data.

## [0.2.64] - 2026-12-14

The latest shopping release is installed. The seller can explain a verified price difference, keep the first suitable gallery photo with the correct price, and handle a budget or product correction after an interruption. The inbox update preserves a human seller's pause and prevents stale replies in the tested scenarios.

Validation passed 1,856 assistant tests, 80 inbox tests and 30 browser and channel scenarios. The installation passed health and integrity checks, and the prior files were verified for recovery. End-to-end customer delivery was exercised in simulation and remains open in the live channel.

## [0.2.63] - 2026-12-14

A shopper comparing two watches saw the difference in price and could continue the purchase in chat. When an image was unusable, the seller kept the first suitable gallery photo with the right name and price. An incomplete stock record no longer implied a dispatch date in this example.

After a brief interruption the shopper changed the strap and lowered the budget. The older photo request was dropped. A human seller then took over and the assistant stayed quiet through a restart. After handback, a new request led to an updated quote and a question about proceeding. A link appeared only when requested.

A fictional bookshop checked price comparisons, equal prices, changed stock and a revised budget. These were isolated tests with synthetic data. No customer received a message and no sale was recorded.

## [0.2.62] - 2026-12-14

A shopper initially asked for a watch similar to a past purchase, then clarified that they meant a model they had viewed online. In this simulation the assistant found the exact watch, kept it selected after a budget change and refreshed the photo and price before offering help with the purchase. It shared one link when asked and respected a request to stop.

A separate bookstore exercise checked what happens when two editions are viewed at the same time. The assistant asks for a product code when the evidence is ambiguous. A staff recommendation, an item in a cart or a prior purchase cannot establish a product view.

The inbox exercise also distinguished a sign-in prompt from a short connection interruption. All scenarios used synthetic data. No live browsing history was retrieved and no message or order was sent.

## [0.2.61] - 2026-12-14

A shopper asked for something similar to their most recent purchase, with no repeats. The simulation distinguishes a confirmed purchase from an item the shopper viewed. When the evidence could not identify a single model, the assistant asked for its code.

The shopper lowered the budget after reopening the conversation. The assistant offered a different watch, checked its price again for a requested photo and asked for confirmation before involving a salesperson. The shopper received a link only after asking for it. The assistant respected a request to stop using purchase history and ended the conversation when asked.

A fictional bookstore tested tied purchase times, mixed purchase channels and withdrawn permission. All examples used synthetic data. No customer was contacted and no order was placed.

## [0.2.60] - 2026-12-14

A shopper asked for two watches within a budget that included delivery. The assistant showed each watch with its photo, name and current price, explained the difference in total cost and waited for the shopper to request a link. Asking for a closer look at the first watch preserved the original order.

In the same exercise, the shopper chose a black dial and then ruled out leather. The assistant kept the dial colour, suggested one matching metal strap and explained when the delivered price exceeded a revised budget. The item price and postage later changed by equal amounts in opposite directions. The assistant explained why the total stayed the same and asked for fresh approval. The shopper declined and the conversation stopped.

A fictional bookstore also tested editions, tied prices, missing fees and duplicate listings. All examples were simulated. No customer received a message and no sale was recorded.

## [0.2.59] - 2026-12-14

A shopper chose a watch and asked how much room was left in their budget for delivery. Across eleven simulated messages, the assistant remembered the watch, showed the requested photo and explained how a different destination put the purchase over budget. When the delivery fee changed during approval, it asked the shopper to confirm the new total.

The shopper declined. The assistant stopped and later shared a link to the same watch when asked. Repeat questions about the same price no longer trigger another sales invitation. A fictional bookstore exercise also checked that a missing delivery fee stays unknown.

All interactions were simulated. No customer received a message and no purchase was made.

## [0.2.58] - 2026-12-14

A shopper returned to a comparison and asked whether two offers could be combined. The assistant kept the chosen watch in view, showed the current price with its photo and explained when an extra saving was only an estimate. After the shopper declined the offer, the assistant sent the product link only when asked.

The exercise also covered a guest, a change in the store’s rules and a shopper withdrawing permission. When purchase history was incomplete, the assistant left eligibility open. A fictional headphone shop tested the eligibility rules independently.

All interactions were simulated. No customer received a message, no discount was applied and no sale was recorded.

## [0.2.57] - 2026-12-14

A shopper asked about a discount, saw the chosen watch and proposed a lower price. The assistant distinguished the current offer from the shopper’s proposal. When the promotion ended, it asked for a fresh decision. The shopper declined and later requested the link to the same watch.

A separate check kept the shopper’s preference for a lighter watch when it exceeded the revised budget. The assistant waited for the shopper to change priorities before suggesting a heavier model.

The exercise also used a fictional headphone shop. All records and conversations were simulated. No customer received a message and no sale was recorded.

## [0.2.56] - 2026-12-14

A shopper returned to a comparison and asked whether the more expensive watch was worth it. The assistant compared the weight and strap material, then explained when the lighter watch might justify the extra cost.

The shopper chose the cheaper watch and saw its photo, name and current price. When that price changed before confirmation, the assistant asked for fresh approval. It shared a link only when asked.

A second example compared two travel bags. All product records, prices and messages were fictional. No customer received a message and no sale was recorded.

## [0.2.55] - 2026-12-14

The leather watch was 13.5 grams lighter. The steel watch cost less. The assistant used the two product descriptions to explain that trade-off. A chain pattern alone could not establish the type of metal.

When the budget dropped, the assistant kept the leather preference until the shopper explicitly switched to metal. It showed the selected watch with a verified photo, name and current price, answered a price-only question and shared a link on request.

All eight messages, prices and product records were fictional. No customer received a message and no sale was recorded.

## [0.2.54] - 2026-12-14

A shopper compared two watches and chose the lighter one. It sold out just before confirmation. The assistant named the unavailable watch and asked whether to check the other one. The shopper could decline or change the budget.

With permission, the assistant showed the other watch with its first verified photo, name and current price. It explained that the watch was 13.5 grams heavier. When the price changed, the assistant asked for confirmation again and shared a link only when requested.

The eight messages and inventory changes were fictional. No customer received a message and no sale was recorded.

## [0.2.53] - 2026-12-14

One watch weighed 13.5 grams less. The other had a case 4 millimetres smaller. When a shopper asked for both advantages, the assistant asked which mattered more. A change of budget then left one choice, so the assistant explained the compromise without repeating the question.

The shopper could rule out a watch, pause, adjust the budget and review the remaining choice in chat with its photo, name and current price. The assistant shared a product link only on request.

This eight-message exercise used a fictional catalogue. No customer received a message and no purchase was made.

## [0.2.52] - 2026-12-14

A shopper returned after a pause to choose a gift. The shopper stated a budget once, then chose a classic style and a leather strap in separate messages. The assistant used those preferences to show a matching watch with its first verified photo, name and current price.

The assistant distinguished dispatch from arrival, asked for confirmation before manual review and shared a link only when requested. An earlier personal purchase could no longer decide which gift to recommend.

The eight messages, purchase history and catalogue were fictional. No customer received a message and no order was placed.

## [0.2.51] - 2026-12-14

The shopper gave a new budget without a currency unit. The assistant asked for that unit and remembered the requested leather strap. The shopper then switched to steel. Each new photo came with the correct watch name and current price.

When the shopper returned to buy, the latest model remained selected. A price change prompted another confirmation. Only an explicit request returned a link. An exact model request blocked a substitution even if another watch was less expensive.

This exercise used a fictional catalogue and simulated messages. No customer was contacted and no order was placed.

## [0.2.50] - 2026-12-14

A shopper asked for a watch similar to a previous purchase. With permission, the assistant used a confirmed purchase and ignored a cancelled order. When the evidence was incomplete, it asked for the exact model code.

A lower budget changed the recommendation. The shopper saw the new watch with its photo and current price, could continue the purchase in chat and received a product link on request. After declining history use, the shopper could still compare a model by code.

This exercise used a fictional catalogue and simulated messages. No customer was contacted and no order was placed.

## [0.2.49] - 2026-12-14

The shopper asked to see the first and third watches. Each picture came with the matching name and price. When the shopper asked about the second picture, the assistant used the new pair in the order shown.

A brand correction brought back the watch the shopper originally had in mind. The price changed during checkout review, so the assistant explained the new amount and asked for confirmation. It shared a link only when requested.

This exercise used a fictional catalogue and simulated messages. No customer was contacted and no order was placed.

## [0.2.48] - 2026-12-14

The shopper asked for time to decide and then withdrew a request for a price alert. The assistant acknowledged the pause without another sales pitch. Viewing a product did not trigger a reminder.

When the shopper returned, the assistant checked the recommended watch again and explained the price difference using the last quote for that model. It shared a link only when asked.

The exercise used a fictional catalogue and simulated messages. No customer was contacted and no live alerts were enabled.

## [0.2.47] - 2026-12-14

The shopper replied with just a measurement. The assistant used the previous question to compare two watch cases, explained the size difference and avoided promising a perfect fit.

The next questions covered warranty details and exchanges. The assistant separated the warranty term from the local service provider and checked the item's discount status before answering. A request to speak to a person paused the automatic replies.

This exercise used fictional products and simulated messages. No customer was contacted and no purchase or exchange was made.

## [0.2.46] - 2026-12-14

The shopper asked whether a gift would arrive by Thursday. The assistant explained what was known about dispatch and asked once whether to look for a cheaper option. With a lower spending limit, it suggested a matching item ready to ship. The least expensive match needed more preparation time.

When the price changed, the assistant asked for approval again. The shopper would buy only if the gift could arrive on time. The purchase stayed on hold because the delivery date was unconfirmed.

The exercise used a fictional catalogue and simulated messages. No real order or delivery took place.

## [0.2.45] - 2026-12-14

The shopper asked for white. The assistant asked whether that meant the dial, strap or case. A one-word answer after reopening the chat was enough to update the recommendation. The shopper then changed brands and asked for just the price. After a pause, a new personal request started a separate search.

The exercise checks that a change in the catalogue can stop an outdated recommendation from turning into a purchase request. A separate simulation checked that an old preference could not override a current choice. The tests used fictional records and simulated delivery. No customer was contacted or charged.

## [0.2.44] - 2026-12-14

A shopper asked about something they had seen online. Without a verified visit, the assistant asked for a product code or a photo. When the shopper changed to a gift and lowered the budget, the assistant kept the requested style and showed a matching item at its updated price. It shared a link only when asked and sought confirmation before continuing the purchase.

The exercise checks a common recommendation mistake. Showing someone an item is weak evidence of their own taste, especially when they are buying for someone else. The test used fictional products and simulated conversations. No browsing history was collected and no sale was recorded.

## [0.2.43] - 2026-12-14

A shopper chooses a model, corrects the order they want help with and asks to speak to a person in the same chat. The exercise checked that a request for text support does not authorize a call. It also checked what happens when the shopper changes their mind while the request is still in progress.

When the shopper returned to the comparison, the assistant remembered the second model, gave just its price and asked for confirmation before proceeding. The exercise used fictional orders and simulated channels. No customer was contacted and no sale was recorded.

## [0.2.42] - 2026-12-14

A shopper reports a payment, returns to the chat and asks about an order. The assistant checks the selected order again when the account is verified and explains what a cancellation means. A receipt photo alone cannot confirm a payment. A reminder already being prepared stops when the payment question arrives.

The exercise used simulated conversations and fictional orders. It covered a change of account, a staff handover and a request to stop. No messages went to customers and no money changed hands.

## [0.2.41] - 2026-12-14

A shopper checks the price of another model, then comes back to the original recommendation. The assistant checks that item again and asks for confirmation before involving a sales colleague. If the price changes, it asks for the new amount to be confirmed. If the shopper declines, the conversation stops there.

The trial also tested duplicate requests, interrupted connections and a return to the conversation. A draft or a shopper’s report of payment cannot establish a completed sale. The exercise used fictional products and simulated transactions. No customer orders or payments were processed.

## [0.2.40] - 2026-12-14

A shopper comparing two models can change the budget and ask for just one price. The assistant keeps the original order of the options and distinguishes the last item discussed from its recommendation.

An offline exercise reopened the conversation between each step, checked the recommended photo and withheld the product link until the shopper asked. It also checked that a price change or missing catalogue evidence could block a link. The exercise used fictional products and simulated delivery.

## [0.2.39] - 2026-12-14

A shopper can correct a product code even when replying to an older suggestion. In simulated conversations the assistant drops the earlier photo, keeps the full model number and gives the updated price. It also explains when a verified photo is missing.

The offline trial covers similar watches and printers. The shopper can decline a link, return to the conversation and ask for it later. The exercise used fictional catalogues and simulated delivery. Live results remain unverified.

## [0.2.38] - 2026-12-14

A release candidate keeps the shopper’s earlier preferences when interpreting an image caption. The catalogue exercise checks that a rejected material stays excluded, the revised price limit holds, and product links appear on request.

Simulated handoffs interrupt voice transcription, photo analysis and follow-up work. An older response stays suppressed even if a colleague immediately returns the conversation. These tests cover the source candidate. Live media support varies by channel.

## [0.2.37] - 2026-12-14

A synthetic store exercise checks that simultaneous retries produce a single reply. When confirmation is lost, the simulated store can reconcile the previous result after a restart. Another test verifies that a revised customer request can proceed after a human returns the conversation. In a separate consent exercise, a visitor reviews a service request and approves a single contact method. Editing the request requires fresh permission. Declining contact records no lead, and a duplicate submission counts only once after a matching receipt. These checks cover an isolated prototype only.

## [0.2.36] - 2026-12-14

A portable offline exercise replays customer preferences and human takeover with matching conversation IDs in separate workspaces. An uncertain reply stays under review and a confirmed reply cannot be repeated. The results describe synthetic tests only.

## [0.2.35] - 2026-12-14

A human takeover now invalidates outstanding automatic replies in the tested chat paths. This prevents a late suggestion from interrupting the conversation. Offline examples cover separate shoppers, product photos, follow-ups and a revised budget after handback. An isolated browser test uses a simulated store backend.

## [0.2.34] - 2026-12-14

A narrow-screen browser exercise checks Persian and English text direction independently and displays the same instant in two time zones. Separate offline tests verify that unknown strap designs cannot qualify as a confirmed alternative. These checks cover isolated examples only.

## [0.2.33] - 2026-12-14

A shopper can rule out a material without choosing its replacement. The watch search checks declared strap designs and skips uncertain matches. If the search comes up empty, an earlier selection can no longer supply a rejected photo. Simulated conversations cover three channels, a restart and a later request for a lower price.

## [0.2.32] - 2026-12-14

New offline checks cover product selection, separate workspaces, interrupted imports and late replies after human takeover. Repeating an import must preserve corrections and deletions. The evaluation uses synthetic records and simulated external services. It establishes local behaviour only.

## [0.2.31] - 2026-12-14

Checking a photo could erase earlier preferences. A correction could also drop the replacement material and the revised spending limit. An anonymous three-channel scenario now finds the one item that satisfies all three requirements, even when the simulated provider repeats stale criteria. These are isolated test results.

## [0.2.30] - 2026-12-14

A shopper who remembered the brand could still be asked for a product code. The assistant now resolves an unambiguous selection from the recent conversation, even after an interruption. If two products match, it asks one question using those options. Synthetic tests covered reordered results, price and stock changes, failed image downloads, draft protection and requests for only a link. These tests measure response behaviour and do not establish delivery or paid sales.

## [0.2.29] - 2026-12-13

A shopper who switched from an available product to a sold-out variant could still get details about the earlier item on the next turn. The assistant now remembers the variant the shopper named and withholds its purchase link when unavailable. Synthetic checks covered short model codes, leading zeros, Persian digits, ambiguous results and requests for a link alone. Standalone verification codes and prices remain outside direct model lookup.

## [0.2.28] - 2026-12-13

The assistant now identifies which products each reply actually offers. In a scripted shopping session the comparison had two links, the cheaper selection had one and the thank-you had none. In a separate test, two clicks on one suggestion counted as one clicked product. Adding a different product to the cart earned the suggestion no credit. The new report depends on storefront events. These examples demonstrate measurement behavior in tests and provide no evidence of sales growth.

## [0.2.27] - 2026-12-13

In a scripted conversation, a request for one less expensive watch produced three watches at the same price as the lowest original option. The assistant now checks for a strictly lower price. When that search found no new match, it explained the result and asked whether a different strap would work. After consent it returned one verified lower-priced option. A separate test kept the original strap when the shopper asked for a price below the second watch. These tests checked catalogue accuracy and conversation flow. They do not measure purchases.

## [0.2.26] - 2026-12-13

Some product replies lost the greeting when repeated prices and links were removed. Direct answers could also skip the greeting. In five scripted Persian openings, the assistant greeted the shopper in one case before the change and all five afterwards. The scenarios cover product lists, business hours, a model lookup and a simple hello. Separate checks cover follow-up questions, requests for brevity, sensitive topics and gift timing. These checks measure response behavior. They do not measure customer satisfaction or sales.

## [0.2.25] - 2026-12-13

A restart used to erase the product list behind a shopper's follow-up. In a synthetic test the assistant previously recovered zero of three options. It now recovers all three in order, remembers the selected pair and uses current stock to choose the faster dispatch option. The same test passed through three channel handlers. Checks also cover expired selections, account changes and revised prices. These results measure conversation continuity. Purchase impact is unknown.

## [0.2.24] - 2026-12-13

A list of inline links could leave the conversation without a record of the selected products. The assistant now checks those links against the current search and preserves their order in product cards. In a targeted example, a list that previously recorded zero cards recorded all three after the change. The next question correctly selected two of them in reverse order. Additional tests cover conflicting product codes, invalid links and unavailable items.

## [0.2.23] - 2026-12-13

Six synthetic questions about dispatch speed previously fell outside the direct comparison path. All six now select the faster option in that scenario. Additional checks cover equal shipping windows, ambiguous follow-ups and incomplete stock records. Three pairs of published products were also checked against store data. These are product selection tests. Purchase impact is unknown.

## [0.2.22] - 2026-12-13

A shopper could ask about the third and first options and get the wrong order or lose the connection to the list. The assistant now reads the requested positions in order and checks both products before comparing them. Eight targeted examples of position handling improved from one correct result to eight. Separate checks with store data confirmed prices, differences and purchase links for three pairs. These tests do not measure sales.

## [0.2.21] - 2026-12-13

A price lookup could stop before the last letter of a model code and select a different variant. The website and messaging assistant now check the full reference and avoid picking a product when several records match. A targeted catalogue check improved from zero to eight correct selections across eight deliberately similar variants. A separate set of eight available products returned matching purchase links. These checks measure retrieval accuracy on a small sample. No sales outcomes were measured.

## [0.2.20] - 2026-12-13

A shop reply could stay in the editor when decorative icons changed during typing. The messaging integration now prepares plain text before verification. Browser tests cover duplicate conversation panels, conflicting message previews, product links and drafts consisting of an image.

## [0.2.19] - 2026-12-13

A live test exposed an incorrect switch from a retail question to the resale workflow. The assistant now checks the actual conversation and product context before switching. Tests cover a retail follow-up, genuine resale requests and selection of the original product reference.

## [0.2.18] - 2026-12-13

An answer to a follow-up question could substitute another product at the same price. The assistant now checks the exact items in the recent selection for a direct request for the least expensive option. Tests cover availability changes, requested colours, price limits and separate conversations. The introduction to a set of product cards can highlight a useful price or delivery difference in one sentence.

## [0.2.17] - 2026-12-13

A shopper who set a maximum price could receive more expensive suggestions. Catalogue search now keeps explicit limits separate from approximate targets and checks the price again before showing cards. The assistant can retain stated preferences during short follow-ups and skip a repeated budget question. Three sample searches returned ten over-budget suggestions before the change and none after it. This check measured relevance, with no claim about sales conversion.

## [0.2.16] - 2026-12-13

A quick follow-up could replace a message preview while the assistant waited for delivery confirmation. The updated inbox lets the new turn proceed without retrying the previous answer or marking it as delivered. A regression test reproduces this timing issue.

## [0.2.15] - 2026-12-13

The business inbox now detects a lost connection even when cached conversations are still visible. It reconnects automatically and checks the current conversation before sending. A new customer question can proceed after an interrupted attempt without repeating the earlier message. Browser and recovery tests cover an outage during response generation, duplicate prevention, restart recovery and operator pauses.

## [0.2.14] - 2026-11-25

The inbox checks the active conversation again when a sales reply is ready. Each incoming message starts with its own error history. An operator can retry one matching request that stopped before submission. Local browser and state tests cover delayed conversation rows, message matching and duplicate prevention.

## [0.2.13] - 2026-11-25

A live business inbox issue left a new private message unanswered. The sales service now bounds response time and hands slow requests to an operator. The browser records only a safe failure stage, rechecks the selected conversation and latest message before sending, and never repeats an uncertain submission. Chromium tests cover the recovery paths. The recipient confirmed that a live reply arrived. An operator can now record receipt and resume that conversation without sending the prior reply again.

## [0.2.12] - 2026-11-25

A catalogue refresh builds its lookup of previous products once. New pages keep their display order and older products remain searchable until the refresh finishes. Contact paging and startup checks request only the count or existence they need. Regression tests covered these queries and catalogue visibility during the refresh.

## [0.2.11] - 2026-11-25

The business inbox answers new private messages by default. An operator can pause or resume a single conversation. The upgrade respects earlier pauses and handoffs. Browser tests covered the first incoming message, operator controls, the upgrade boundary and restart recovery.

## [0.2.10] - 2026-11-24

New catalogue pages become searchable as they arrive. When a full refresh is underway, a compact restart marker records that work is unfinished. Intermediate snapshots are spaced apart and the completed catalogue is saved at the end. Tests verified the retained marker, complete results and one full write for a short multi-page refresh.

## [0.2.9] - 2026-11-24

The catalogue now saves a complete, replaceable snapshot in the background. A slow write can no longer occupy the same event loop that serves conversations. Tests deliberately held up the writer while the event loop serviced another task and checked that a failed write left the previous catalogue readable.

## [0.2.8] - 2026-11-24

A message from the business account switches automated sales replies for a single private conversation. The assistant can include product links and leave the conversation with an operator. Browser tests covered the route from a simulated inbound message to a matching outgoing echo, recipient mismatch, copied commands and restart recovery. Real customer messages were excluded from these tests.

## [0.2.7] - 2026-11-24

The shopping assistant keeps an explicit watch reference and the shopper’s stated criteria when comparing alternatives. A short follow-up can call out a known difference in movement or price. Seventy regression tests covered conversation, filters and identity. The running service reported the new release after restart.

## [0.2.6] - 2026-11-24

The inbox check now opens the service’s conversations overview from a signed-in account. It distinguishes the account menu, the conversations section and the list itself. The business account remained signed in when its browser reopened. A separate operator connection confirmed visible conversation tabs and list rows. The check left individual conversations closed. Seven browser and control tests passed, including tests for a fresh login prompt and repeated checks in the same browser.

## [0.2.5] - 2026-11-24

The business inbox pilot recognizes the header and list that the web application displays for conversations. A Chromium test exercised visible navigation, hidden controls, a sign-in page and a different site. The status report contains a screen category and navigation indicators. Six browser and control tests passed.

## [0.2.4] - 2026-11-24

When the assistant presents watches, it can point out a documented difference in movement or identify the least expensive option when every displayed price is known. Follow-up replies stay with the shopper’s question. Conversation, watch comparison, account verification, marketplace and media tests exercised these paths.

A separate business inbox pilot kept its browser running between two disconnected operator sessions. Account sign-in and customer reply delivery are still pending verification.

## [0.2.3] - 2026-11-24

Shoppers can ask in Persian for a watch with a particular dial, strap or case colour, a recorded audience, and a range of case diameters. The assistant keeps these constraints together and asks which to change when the catalogue has no exact match. Checks used real catalogue attributes and included requests with no matching watch.

## [0.2.2] - 2026-11-18

Watch comparisons now include functions recorded under the store’s additional-functions and calendar attributes. A live request returned three available alternatives and showed a documented shared feature for each. The release passed 88 assistant checks and eight media checks.

## [0.2.1] - 2026-11-18

Returning customers can use a watch from their purchase history to compare available models. Verification persists within the same private chat. The installed service produced a catalogue-backed comparison and rejected unverified requests for personal order data.

## [0.2.0] - 2026-11-17

Installed verified marketplace and loyalty context; real customer message delivery remains unverified.

- Private customer reads require conversation-bound mobile verification; codes and access proofs stay outside model and profile context.
- Existing marketplace and loyalty producers supply customer facts, with distinct submission, publication, authenticity, points, wallet and tier states.
- Minimal verified commerce snapshots support management profiles without silently merging conflicting accounts.
- Failed or incomplete synchronization acknowledgements preserve the export cursor for retry.
- Local Python regressions, isolated commerce/identity integration, static analysis and packaging gates passed. Installed files, service health and live authentication boundaries were checked without sending customer messages.

## [0.1.1] - 2026-08-17

Conversation identity as a precondition for stateful gating.

### Changed

- Per-conversation state (purchase lifecycle, rejection memory) now requires a stable channel-and-identity key before it is written or read. A request that arrives without an identity is treated as anonymous rather than merged into a shared record.

### Fixed

- Anonymous conversations no longer collapse onto a single shared state record. A delivery confirmation on that shared record could switch the post-purchase boundary on for unrelated visitors and suppress their product recommendations — the assistant would describe products it then never sent. Stateful guards now fail open for anonymous conversations: nothing is persisted or gated for them, so they always receive recommendations, while identified conversations keep full post-purchase handling.

### Tests

- Regression coverage proving a degenerate conversation key persists no state and never suppresses recommendations, even with the post-purchase gate fully enabled, while an identified post-purchase conversation still gates correctly.

## [0.1.0] - 2026-08-16

Initial public showcase of the staged-rollout architecture for a live,
multi-channel WooCommerce sales assistant.

### Documented

- Evidence-based, read-only audit that named the causes of weak behavior before any production change.
- Deterministic safety guards deployed inert, proven not to change any live reply, then raised per feature.
- Fail-closed transaction-claim guard: no order, payment, reservation, or shipment claim ships without a matching successful tool result.
- Post-purchase boundary that closes the sales cycle after a confirmed delivery and reopens only on explicit new-purchase intent.
- Follow-up messages revalidated against current purchase state at send time.
- Persisted purchase-lifecycle state, isolated from the customer profile store.
- Consultative decision engine reaching real traffic as a conversation-sticky five-percent canary, with the model writing within a contract.
- Privacy-safe control/candidate event stream (hashed identifiers, whitelisted fields) and feature-level automatic rollback.
