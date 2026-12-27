# From the shop floor to my desk

[Türkçe](./README.md) · **English**

I’m Hazar, an entrepreneur. I run experiments to satisfy my curiosity, try to solve problems in my own life with technology, and share what I learn.

I run a menswear store. Some days I find myself wondering what a customer really meant when they said, “That’s expensive.” Lately I’ve also been wondering how well an AI assistant could get to know me.

## Does your Jarvis really know you?

You’ve probably seen people showing off their own versions of Jarvis on Instagram. Whenever I watch those videos, I wonder **what difference the assistant makes once the camera stops rolling.**

Imagine I walked away from a project a year ago, even though I was excited about it. Today I bring the idea up again with **ARYA**. Here’s how I’d like that conversation to go.

> **Me** — Think we should give it another shot?
>
> **ARYA** — You came up with that idea to solve a problem at the store. Later, you told me you were working every evening and hardly saw your friends. Want to find a way to try again and keep your evenings free?

The word that matters to me here is “evenings.” An assistant that remembers what sparked the idea, what was happening in my life and why I walked away can help me find a different way forward today.

### That’s why I’m building ARYA

I want a personal AI assistant that gets to know me over the years. I want it to understand what my friends mean to me, what we’ve been through together and how those experiences shaped me. Sometimes I’d like it to offer advice. Other times I’d like it to ask, “Do you still feel that way?” That’s part of what emotional intelligence in an assistant means to me.

I’m bringing different parts of my life together in ARYA’s desktop app, from my store to my workouts and the data I track about my body. The app also includes a 3D model of my home.

**Beynim** is the 3D knowledge graph I’m building to explore ARYA’s memory. I can see how people, notes and projects are connected and follow a link back to the original note to understand why a connection was made.

*I want that memory to stay with me even when I switch AI models. ARYA’s code and my personal records stay private.*

## Five projects, five questions

| Project | What I’m trying to find out |
| --- | --- |
| **ARYA** | How well can an AI get to know someone over the years? |
| **[Satış Ligi](./satis-ligi/README.en.md)** | Can an AI apply a lesson from a lost sale to its next customer? |
| **Bay Etiket** | How can a problem on the shop floor today become a lesson for the whole team tomorrow? |
| **Bay Doktor** | How can AI help me make sense of years of personal health records? |
| **Bay Yönetmen** | Can one person build a production team with AI? |

### [Satış Ligi · Sales League](./satis-ligi/README.en.md)

Two AI agents try to sell suits to the same ten fictional customers. How can a customer say “I’ll take it” and the sales assistant still score zero?

[Read both conversations and guess the score →](./satis-ligi/README.en.md)

### Bay Etiket

I turn problems I encounter on the shop floor into short lessons. How would you explain to a customer why one suit costs more than another?

### Bay Doktor

*Personal health and AI*

If you saw a doctor today, how much could you recall about the tests you’ve had, the medications you’ve taken and the changes in your life over the past five years?

Imagine my doctor asks, “What changed around that time?” I can find the date of a blood test. But how was I sleeping then? How often was I working out? Which medications and supplements was I taking?

I’m building Bay Doktor to help me answer those questions from my own records. I’m experimenting with AI agents that take on different tasks.

- Compare lab results across dates, taking units of measurement into account
- Look at medication and supplement history alongside sleep, nutrition and activity records from the same period
- Have a separate reviewer check each assessment against the records behind it

I want to walk into an appointment with a clearer idea of what to share and which questions to ask.

*This personal project isn’t intended for diagnosis or treatment. My health records and the source code stay private.*

### Bay Yönetmen

*AI-assisted video production*

I have an idea. How do I put together a team to research it, write the script, design the scenes and give the finished video an honest critique?

With Bay Yönetmen, I’m experimenting with assigning each stage to a different AI agent.

| Stage | What I’m working on |
| --- | --- |
| Research | Choosing a topic, checking sources and finding out what viewers want to know |
| Script | Story structure and pacing |
| Illustration | Keeping a character recognizable across scenes |
| Animation | Movement, camera work and staging |
| Sound | Voiceover, music and sound design |
| Editing | Bringing the visuals and audio together |
| Review | Having an agent outside the production process look for mistakes |

**Can the team learn my visual taste over time?**

When I choose between two drawings of the same character, I record why. Say I like the expression in one and the posture in the other. Can we keep both details in the next scene without my having to describe them all over again?

*In development · Closed source*

## Experiment notebook

<details>
<summary><b>Sales League · How I cut the wait for a simulated customer’s reply</b></summary>

I chose 23 points in conversations with three fictional customers. At each one, I timed the customer model’s reply on both XHigh and Medium. I kept the customer profile, conversation history and the seller’s last message identical across both settings.

| Response time | XHigh | Medium |
| --- | ---: | ---: |
| Mean | 61.01 s | 15.42 s |
| Median | 52.31 s | 15.78 s |

Medium was faster in all 23 comparisons. In this test, the average wait dropped by **74.7%**.

The customer made the same decision under both settings at every step. Yet one reply implied the customer had already tried on a garment before choosing a size. Matching decisions don’t establish equal response quality. I didn’t measure sales performance in this test.

</details>

<details>
<summary><b>ARYA · Can I build a clear voice from ten minutes of audio?</b></summary>

I tested a voice I designed for ARYA using Piper. I trained a small model for 650 epochs on 222 sentences, roughly ten minutes of audio. The words sounded muddy to me, so I haven’t connected this version to ARYA.

</details>

---

If **your assistant** could remember one experience from years ago, how would that change its answer to you today?
