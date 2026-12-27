<p align="center">
  <a href="https://jobabai.com/en">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banners/banner-en-dark.webp">
      <img src="assets/banners/banner-en.webp" alt="Jobab AI: your business, always answering. A chat about honey beside the finished order slip." width="100%">
    </picture>
  </a>
</p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.bn.md">বাংলা</a></p>

<p align="center">
  <a href="https://jobabai.com/en"><img src="assets/branding/button-website-en.png" alt="Visit the website" height="46"></a>
  &nbsp;
  <a href="https://jobabai.com/en/demo"><img src="assets/branding/button-demo-en.png" alt="Try the demo" height="46"></a>
</p>

# Jobab AI

**Jobab AI is an AI assistant for online businesses.** A customer asks a question in chat. Jobab understands it, looks up the price, the stock and the delivery charge in the shop's own list, and answers in the customer's language. When the customer agrees, it shows the full bill and writes up the order. When a person is needed, it calls your team.

“Jobab” (জবাব) is the Bangla word for “answer”. It is made in Dhaka, Bangladesh, for shops whose customers write in Bangla, English and Banglish.

<p align="center"><a href="https://jobabai.com/en/demo"><img src="assets/demos/message-to-order-en.webp" alt="One message becomes an order: the question, the check in the product list, the reply, the order slip" width="100%"></a></p>
<p align="center"><sub>From “how much is it?” to an order number. <i>Demo with sample data.</i></sub></p>

<details>
<summary><b>Contents</b></summary>

- [What it does](#what)
- [How it works](#how)
- [A look inside](#look)
- [Who it is for](#who)
- [Where customers write](#where)
- [What a business gains](#benefits)
- [Compared with an ordinary chatbot](#compare)
- [The parts of Jobab AI](#modules)
- [Questions](#questions)
- [Getting started and contact](#begin)
- [Copyright](#rights)

</details>

<a id="what"></a>

## What it does

|  | What it means |
|---|---|
| **[Answers from your own list](docs/en/modules/assistant.md)** | Price, stock and delivery come from the shop's information, never from memory. |
| **[Bangla, English and Banglish](docs/en/modules/assistant.md)** | Customers write as they like, and the reply comes back the same way. |
| **[Chat on your website](docs/en/modules/website-widget.md)** | In your colour, on the product page, from the question to the order. |
| **[Orders with consent](docs/en/modules/order-management.md)** | The full bill first. Nothing is ordered before the customer says yes. |
| **[One inbox for the team](docs/en/modules/customer-support.md)** | Who wrote, from where, and who needs a person now. |
| **[A person when it matters](docs/en/modules/customer-support.md)** | Complaints, health and special prices go to your team, and the assistant stays quiet. |
| **[Alerts that matter](docs/en/modules/automation.md)** | New orders and waiting customers reach your team's group. |
| **[Several businesses, one login](docs/en/modules/dashboard.md)** | Each with its own products, prices, team and customers. |

<a id="how"></a>

## How it works

1. **You prepare.** Products with prices and stock, and a few written rules on delivery, payment and returns.
2. **A customer asks.** On your website, your Facebook page or your WhatsApp number.
3. **Jobab checks and answers.** From your current list, in the customer's language. What is not written there goes to your team.
4. **The customer sees the bill and says yes.** Only then is the order written.
5. **Your team hears of it** and calls to confirm before anything is packed.

```mermaid
flowchart TD
  A(["Customer asks a question"]) --> B["Jobab reads the question"]
  B --> C{"Is the answer in the<br/>shop's list or rules?"}
  C -- "Yes" --> D["Reply with price,<br/>stock and delivery"]
  C -- "No" --> K["A person from the<br/>team replies"]
  D --> E{"Wants to buy?"}
  E -- "Another question" --> B
  E -- "Yes" --> F["Full bill is shown"]
  F --> G{"Customer agrees?"}
  G -- "Not yet" --> B
  G -- "Yes" --> H["Order is written,<br/>number is given"]
  H --> I(["Team is told and<br/>calls to confirm"])
  classDef step fill:#EAF8FD,stroke:#0DB9E8,color:#0C1330
  classDef ask fill:#FFFDF3,stroke:#FFB020,color:#0C1330
  classDef person fill:#191928,stroke:#191928,color:#FFFFFF
  class A,B,D,F,H step
  class C,E,G ask
  class K,I person
```

All twelve steps, from the first talk to the confirmed order: [How Jobab AI works](docs/en/how-it-works.md)

<a id="look"></a>

## A look inside

<table>
<tr>
<td width="50%" valign="top"><a href="assets/screenshots/en/demo-order.webp"><img src="assets/screenshots/en/demo-order.webp" alt="Bill first, order after a yes: The customer sees the full bill and agrees. Only then is the order written."></a><br><sub><b>Bill first, order after a yes.</b> The customer sees the full bill and agrees. Only then is the order written. <i>Demo with sample data.</i></sub></td>
<td width="50%" valign="top"><a href="assets/screenshots/en/widget.webp"><img src="assets/screenshots/en/widget.webp" alt="Website chat widget: The chat in the corner of a shop's own page. It knows which product the visitor is looking at."></a><br><sub><b>Website chat widget.</b> The chat in the corner of a shop's own page. It knows which product the visitor is looking at. <i>Demo with sample data.</i></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="assets/screenshots/en/channel-messenger.webp"><img src="assets/screenshots/en/channel-messenger.webp" alt="Messenger: A chat in a Facebook page's inbox: the shade, the address, the bill, the order."></a><br><sub><b>Messenger.</b> A chat in a Facebook page's inbox: the shade, the address, the bill, the order. <i>Demo with sample data.</i></sub></td>
<td width="50%" valign="top"><a href="assets/screenshots/en/dashboard-overview.webp"><img src="assets/screenshots/en/dashboard-overview.webp" alt="Dashboard: overview: What came in today, what is waiting and what the week looked like."></a><br><sub><b>Dashboard: overview.</b> What came in today, what is waiting and what the week looked like. <i>Demo with sample data.</i></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="assets/screenshots/en/handoff.webp"><img src="assets/screenshots/en/handoff.webp" alt="A person takes over: An allergy question goes to a person. While they write, the assistant stays quiet."></a><br><sub><b>A person takes over.</b> An allergy question goes to a person. While they write, the assistant stays quiet. <i>Demo with sample data.</i></sub></td>
<td width="50%" valign="top"><a href="assets/screenshots/en/phone.webp"><img src="assets/screenshots/en/phone.webp" alt="On a phone: The website, the chat and the dashboard on a phone, by day and by night."></a><br><sub><b>On a phone.</b> The website, the chat and the dashboard on a phone, by day and by night. <i>Demo with sample data.</i></sub></td>
</tr>
</table>

More pictures: [Screenshots](docs/en/screenshots.md). All shops, people, phone numbers and prices in the pictures and examples are made up.

<a id="who"></a>

## Who it is for

| Business | A customer asks |
|---|---|
| **Grocery and food** | How much is 500 g of honey? When would I get it in Dhaka? |
| **Fashion and clothing** | Do you have this T-shirt in black, XL? |
| **Electronics and gadgets** | How long does the battery last? Is there a warranty? |
| **Beauty and cosmetics** | Is the nude shade available? I have an allergy, can I use it? |
| **Restaurants and bakeries** | A two-pound chocolate cake for Friday evening, please. |
| **Service businesses** | What does a logo cost? Can we talk tomorrow? |
| **Furniture** | My door is 75 cm wide. Will this chair go through? |
| **Footwear** | My foot is 26 cm long. Which size should I take? |
| **Education and coaching** | Is there a seat in the afternoon batch? What is the fee? |
| **Wholesale** | What is the price for ten cartons? Are they in the warehouse? |
| **Jewellery** | Do you have this ring in size 14? Is it 925 silver? |
| **Digital products** | Does this template open in the free version? How do I get the file? |
| **E-commerce shops** | I need a gift for my mother, under ৳1,000. What would suit? |
| **Marketing agencies** | Is the offer on your page still on? (asked on a client's page) |

What Jobab does with each question: [Which businesses it suits](docs/en/industries.md)

<a id="where"></a>

## Where customers write

|  | What comes in | What goes out |
|---|---|---|
| **[Website chat](docs/en/modules/website-widget.md)** | Visitors' questions and the page they are on | Answers, product cards, bill and order |
| **[Messenger](docs/en/modules/messenger.md)** | Messages, comments and photos | Replies, prices, bill and order number |
| **[WhatsApp](docs/en/modules/whatsapp.md)** | Messages to the business number | The same answers from the same list |
| **[WooCommerce](docs/en/modules/woocommerce.md)** | Products, variations, prices, stock and delivery zones | Orders the customer has agreed to |
| **[Telegram, for the team](docs/en/modules/automation.md)** | Your team's “I've got this one” | New orders, waiting customers, the daily summary |

Jobab is opened for one business at a time. Which channels and parts you can begin with, we say plainly before anything starts. Some channels also have approval steps of their own.

<a id="benefits"></a>

## What a business gains

| For the business | For its customers |
|---|---|
| **Customer service gets lighter.** The everyday part of the talking is done, and your team keeps the part that needs a person. | **An answer while the interest is fresh.** There is no “we will get back to you”. |
| **The same question, not typed again.** Price, stock and delivery are asked all day long. You write the answer down once. | **In their own language.** Bangla script, English letters or both in one sentence. |
| **Orders come in tidy.** Name, number, address and total, in the same shape every time. | **The whole bill before a yes.** Delivery is in it, so nothing is added at the end. |
| **Conversations stay together.** Who asked what, and how it ended, can be found again. | **A person when they want one.** Asking once is enough. |
| **Several businesses at once.** One login, separate rooms. No more quoting one shop's price in another shop's chat. | **No starting from zero.** What was said before is still known when they write again. |

The full list: [What it changes for a business](docs/en/benefits.md)

<a id="compare"></a>

## Compared with an ordinary chatbot

|  | Ordinary chatbot | Jobab |
|---|---|---|
| **Where the answers come from** | Buttons and texts set up in advance, or a guess | The shop's own products, prices, stock and rules |
| **When a price changes** | The answers have to be changed too | The next reply has the new price |
| **How customers may write** | As the menu allows | In their own words, in Bangla, English or Banglish |
| **When it does not know** | Repeats itself or invents something | Says so and calls a person |
| **Where the chat ends** | “Please call this number” | At an order the customer has agreed to |

<a id="modules"></a>

## The parts of Jobab AI

| Part | In one line |
|---|---|
| [Jobab AI Assistant](docs/en/modules/assistant.md) | Understands the question, looks in your list, then answers. |
| [Jobab Website Chat Widget](docs/en/modules/website-widget.md) | Asked on the page, answered on the page. |
| [Jobab Business Dashboard](docs/en/modules/dashboard.md) | The whole day of the shop on one screen. |
| [Jobab Order Management](docs/en/modules/order-management.md) | The chat ends and the order is ready. |
| [Jobab Automation](docs/en/modules/automation.md) | The right alert, to the right person, on time. |
| [Jobab WooCommerce Integration](docs/en/modules/woocommerce.md) | Prices stay in WooCommerce. Answers go to the chat. |
| [Jobab Messenger Integration](docs/en/modules/messenger.md) | Asked in the inbox, ordered in the inbox. |
| [Jobab WhatsApp Integration](docs/en/modules/whatsapp.md) | The number your customers already know. |
| [Jobab Customer Support System](docs/en/modules/customer-support.md) | Where a person is needed, your team steps in. |

<a id="questions"></a>

## Questions

<details>
<summary><b>How do I begin?</b></summary>

Play the customer in the [demo](https://jobabai.com/en/demo) first. Then [register your interest](https://jobabai.com/en/contact) and tell us what you sell and where. We look at your products and channels and say when and how you could begin. There is no self sign-up on the website.

</details>

<details>
<summary><b>What does it cost?</b></summary>

Prices have not been announced. The [pricing page](https://jobabai.com/en/pricing) already compares what each plan includes.

</details>

<details>
<summary><b>Could it quote a wrong price?</b></summary>

The price comes from your shop's information and is checked again before it is sent. AI is still not perfect, so your team confirms by phone before anything ships.

</details>

<details>
<summary><b>Can it order without the customer's consent?</b></summary>

No. The customer sees the full bill first, and the order is written only after a clear yes.

</details>

<details>
<summary><b>Who can see my customers' data?</b></summary>

Your team. One business must never see another's data. The [security page](https://jobabai.com/en/security) and the [privacy policy](https://jobabai.com/en/privacy) say more.

</details>

<details>
<summary><b>Is the source code here?</b></summary>

No. Jobab AI is proprietary commercial software and its source code is private. This repository holds the presentation and the public documentation.

</details>

All questions: [Questions people ask](docs/en/faq.md)

<a id="begin"></a>

## Getting started and contact

Play the customer in the [interactive demo](https://jobabai.com/en/demo). If you like what you see, [register your interest](https://jobabai.com/en/contact) and tell us what you sell and where. We answer by phone or email and look at your shop first. There is no self sign-up on the website, and nobody will ask you for a password.

| | |
|---|---|
| **Website** | [jobabai.com](https://jobabai.com/en) |
| **Demo** | [jobabai.com/en/demo](https://jobabai.com/en/demo) |
| **Contact** | [jobabai.com/en/contact](https://jobabai.com/en/contact) |
| **Documentation** | [English](docs/en/README.md) · [বাংলা](docs/bn/README.md) |
| **Changes** | [CHANGELOG](CHANGELOG.md) |

<a id="rights"></a>

## Copyright

> Jobab AI is proprietary commercial software.
>
> This public repository is maintained for product showcase, documentation and demonstration purposes.
>
> The application source code, internal systems, proprietary business logic and implementation are privately maintained.
>
> All rights reserved.

© 2026 Mizanur Rahman. Details: [LICENSE](LICENSE.md)

<sub>WordPress, WooCommerce, Facebook, Messenger, WhatsApp, Telegram and other names belong to their owners. They are used only to say what Jobab AI works with. No partnership or endorsement is implied.</sub>
