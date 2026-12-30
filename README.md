# Akira: a WhatsApp assistant for small businesses

Small South African businesses run on WhatsApp. Orders, bookings and "are you free Saturday?" arrive in one long list of chats, and the owner answers between clients. This prototype gives them an assistant that takes the booking or order, works out the price, sends the payment link and only asks the owner when it needs a person. The owner gets a portal where chats, orders, diary, stock and their own website stay in step.

Akira is a made-up hair salon that shows how it works. An owner can also set up a different business by describing it in a chat.

![A 39-second walk-through: a client books braids, pays a deposit and asks a question, the owner answers it in the portal, and the client gets the answer in the same chat](images/demo.gif)

*39 seconds, recorded in the web chat with the AI switched off, so every reply here comes from the script.*

> This repository is a showcase. The code is private, and I'm happy to walk through it or give access for an interview. You can reach me through [my GitHub profile](https://github.com/KatekaniN).

## What it does

![The owner's chats: everyone in one list, with the open order beside the conversation](images/chats.png)

| | |
| --- | --- |
| ![A client booking in the chat next to the salon's website](images/client.png) | ![Insights that say what to restock and which day to fill](images/insights.png) |
| **The client's side.** The salon's website, with the assistant next to it. | **Insights.** What to do next, with the numbers behind it. |
| ![The diary, showing free hours for each stylist over two weeks](images/diary.png) | ![Orders grouped by the next step](images/orders.png) |
| **Diary.** Free hours for each person, and one day in full. | **Orders.** Grouped by what has to happen next. |

## How a message is handled

1. **Check it.** The webhook's signature is checked, and a message that arrives twice is handled once.
2. **Try the script.** Bookings, orders, prices and common questions are answered without AI.
3. **Try Claude.** If the script can't answer, Claude can, using only the shop's own details. Amounts and links are checked before the reply goes out.
4. **Ask the owner.** If neither can answer, the question goes to the owner and the booking carries on. The owner's answer goes back in the same chat.

## Design decisions

- **The AI never decides about money or time.** Prices, travel fees, deposits, stock and free times come from code. If a reply contains an amount or link the code didn't supply, it goes to the owner instead of the client.
- **The script answers first.** Common questions cost nothing and still work when the AI is off or over its daily budget. Token use and cost are logged for every call.
- **Webhooks assume the worst.** Signatures are checked against the raw request body, deliveries that arrive twice are handled once, and only checkouts this app created can mark an order paid.
- **Messaging and payments can be swapped.** Twilio, Meta, Yoco, Paystack and the pretend versions sit behind two small interfaces, chosen in one place.
- **Suggestions end in something to do.** Restocking works from the last four weeks of sales and how long new stock takes, so it can say how many to order and by when.
- **WhatsApp's 24-hour rule is part of the design.** If someone last wrote more than 24 hours ago, the message waits and the owner can see that.

## Built with

TypeScript throughout. **Server:** Node.js, Express 5, SQLite, Zod, Vitest. **Web:** React 19, Vite. **Services:** Twilio (WhatsApp), Yoco and Paystack (payments), Claude (Anthropic API).

It has 252 automated tests. Many of them run whole conversations against the real server, with pretend WhatsApp and payments.

## Where it stands

It's a working prototype, not a product. No real business uses it, and the salon, its clients and its sales are made up. WhatsApp runs on Twilio's test number, and payments are pretend or in test mode. It runs on one machine with SQLite, and the owner's portal opens with a private link instead of an account.

## How it was built

I built this with Claude Code. I set the direction, decided how the product should behave, tested it and sent back what was wrong. Claude Code wrote most of the code.

*Not affiliated with WhatsApp, Meta, Twilio, Yoco or Paystack.*
