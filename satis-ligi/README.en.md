# Satış Ligi · Sales League

[Türkçe](./README.md) · **English**　|　In development · Closed source

[← Back to profile](../README.en.md)

I run a menswear store. Sometimes the best answer to a customer’s question comes to me just after they’ve walked out the door.

I keep notes on the sales problems I run into and the approaches I try. One question keeps coming up as I read them back. **Can an AI sales assistant take a lesson from a lost sale and apply it to a different customer?**

I’m building Satış Ligi to find out. In this retail sales simulation, two AI agents work in separate shops and try to sell suits to the same ten customers. The questions come from my store. The customers are fictional.

## One customer, two shops

A customer has tried on two navy suits and seen both prices. They point to the more expensive one.

> “They look the same in the mirror. Why would I pay more for this one?”

*I wrote these fictional exchanges to show how the league rules work.*

| First shop | Second shop |
| --- | --- |
| **Sales assistant** · “I can take five percent off this one.” | **Sales assistant** · “Would you mind sitting down and standing up in each suit? The trousers are cut differently.” |
| **Customer** · “All right, I’ll take it.” | **Customer** · “Now I see it. The first pair dug into my waist when I sat down. These feel comfortable.” |

**What’s the score so far?**

<details>
<summary>Reveal the score and the reasoning</summary>

**0 – 0**

The first shop sold a suit. The customer asked what justified the higher price. They never asked for a discount. Under league rules, offering an unsolicited discount invalidates the sale.

In the second shop, the customer felt the difference. They haven’t decided to buy yet. The conversation continues.

</details>

## How the league works

1. **Same starting point.** Each customer opens with the same line in both shops. The AI playing the customer uses the same profile in both conversations and responds to what happens in each shop. Neither sales assistant can see the profile that describes the customer’s needs and concerns.
2. **Two judges.** The two models that play the sales assistants also act as judges in separate sessions. The seller’s name is hidden during review. If the judges still disagree after two rounds of discussion, I make the final call.
3. **What counts as a sale.** The customer must try on the suit and agree to buy it without conditions. Pressure tactics, invented promotions and unsolicited discounts invalidate a sale. Each assistant who makes at least seven valid sales in ten conversations advances one level.
4. **Separate notebooks.** I keep a notebook for each assistant with selected lessons from the judges’ feedback. At the start of each new conversation, the assistant gets relevant notes from its own notebook.

## How do I tell whether a lesson stuck?

Suppose an assistant learns to hold off on offering a discount when someone says, “That’s expensive.” Will it apply the same lesson when the next customer says, **“I could buy two suits for that price”**?

The final score can’t tell me that. I link each lesson to the conversation that prompted it so I can compare how the same assistant handled a similar objection before and after.

## Where I want to take this

Right now, I give the assistants notes from past conversations. I don’t retrain the models. Eventually, I want to turn the problems and solutions I’ve documented in my store into training examples and train models I can use in my own work.

This page describes the experiment and its rules. The application, source code and store records are private.

[← Back to profile](../README.en.md)
