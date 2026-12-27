<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="../../docs/bn/how-it-works.md">বাংলা</a></p>

# How Jobab AI works

The whole road, from getting to know each other to an order your team has confirmed.

<p align="center"><img src="../../assets/demos/message-to-order-en.webp" alt="One message becomes an order: the question, the check in the product list, the reply, the order slip" width="860"></p>
<p align="center"><sub>One question on its way to an order. <i>Demo with sample data.</i></sub></p>

## Twelve steps

### 1. You tell us about your business

Fill in the short form on the website: what you sell, where you sell it and how many messages a day bring. We look at it and get in touch. This step costs nothing, and no password is ever needed.

### 2. You write down your rules

Delivery charges and days for each area, how customers pay, and when something can be returned. A few plain sentences are enough. Jobab says what you wrote and nothing beyond it.

### 3. Your products are added

Name, photo, sizes or packs, price and stock. A WooCommerce store already has all of this, so nothing has to be typed twice.

### 4. Your Facebook page is connected

You give permission on Facebook's own screen, as the page's admin. Jobab never asks for your password. Facebook has its own steps for this, so we agree the date together.

### 5. The chat appears on your website

A button in the corner, in your shop's colour. It knows which product the visitor is looking at, and everything up to the order can be settled right there.

### 6. WhatsApp works the same way

Customers write to your business number. The same assistant answers from the same list, so the price is the same everywhere.

### 7. Jobab understands the question

Bangla, English or Banglish, with spelling mistakes, or as a photo with “do you have this?” It remembers what was said before, so “two of those” is enough.

### 8. It checks product, price and stock

Before every answer it looks in your current list. If the price changed a minute ago, the new one is used. What is sold out is not offered.

### 9. The customer gets a reply

Short, polite and in the customer's language. If your list does not hold the answer, Jobab says so and asks your team instead of inventing one.

### 10. The order is made with a clear yes

Jobab takes the name, phone number and address, then shows the full bill with delivery. Only when the customer agrees is the order written and a number given.

### 11. You hear about it

A message goes to your team's group on Telegram, and the order stands in the list. Someone calls the customer to confirm before it is packed.

### 12. A person takes over when needed

When a customer asks for a person, complains, or asks something only you can decide, the chat goes to your team. Jobab stays quiet until you hand it back.

## The same road as a drawing

<p align="center"><img src="../../assets/diagrams/how-it-works-en.webp" alt="Six stops: a customer writes, Jobab reads the question, looks at the product list, the customer gets a reply, the order is written, the team knows. If the answer is not in the list, the team is called." width="860"></p>
<p align="center"><sub>What happens after one message. <i>Demo with sample data.</i></sub></p>

And with every turn a conversation can take:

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

## Three promises

- Jobab does not guess. What is not in your list or your rules is passed to your team.
- Nothing is ordered before the customer has seen the full bill and said yes.
- Jobab never claims to be a person, and a person can take over at any time.

---

[Documentation](README.md) · [Back to the main page](../../README.md) · [jobabai.com](https://jobabai.com/en)
