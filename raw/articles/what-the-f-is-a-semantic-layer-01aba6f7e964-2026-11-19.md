---
title: "What the f*** is a semantic layer?"
subtitle: "Is it just an add-on to your data platform?"
author: Vu Trinh
publication: Data Engineer Things
source_url: https://blog.dataengineerthings.org/what-the-f-is-a-semantic-layer-01aba6f7e964
medium_url: https://medium.com/@vutrinh274/what-the-f-is-a-semantic-layer-01aba6f7e964
retrieval_url: https://vutr.substack.com/p/free-what-the-f-is-a-semantic-layer
retrieval_note: "The captain's source URL is the Data Engineer Things / Medium post. Direct and format=json fetches from this environment were blocked by Cloudflare, and the Medium HTML preview was truncated. Full text was captured from the author's free Substack republication of the same article (same title, subtitle, author, and date)."
published_at: 2026-11-19
published_at_utc: 2026-11-19T05:15:33.043Z
retrieved: 2026-12-03
retrieved_timezone: Asia/Bangkok
wordcount_source: 2181
substack_post_id: 224243443
images: 17
image_inventory:
  - file: 01-7a0ec84d-a32d-4f6c-91d4-cd5a27942835_2000x1429.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/7a0ec84d-a32d-4f6c-91d4-cd5a27942835_2000x1429.png
    bytes: 406786
    sha256: 6ca3a9dcd180f423467ff1b397bb11a396434b6e00fba255e101ce70265d2fdc
  - file: 02-ea53c2ca-ba77-4c34-9a58-505ce5451394_1522x652.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/ea53c2ca-ba77-4c34-9a58-505ce5451394_1522x652.png
    bytes: 334407
    sha256: 90e0e2f6a5be34b1d06c39467043342622d6921fa53973e27ea9ffdd94f3b1f9
  - file: 03-1174e744-4885-4272-9c09-a78541f154b1_1140x292.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/1174e744-4885-4272-9c09-a78541f154b1_1140x292.png
    bytes: 130698
    sha256: 9628d9be13c11c9e0e34aefff71b156724fb39f1f158a01bfa22c34ce48379c1
  - file: 04-6512ae80-33aa-4491-919d-19967898dc69_496x348.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/6512ae80-33aa-4491-919d-19967898dc69_496x348.png
    bytes: 52043
    sha256: 8ad409480278c563b23d0c8c92b1bc26ba97ac2d566c1624ebc9306a6f753761
  - file: 05-e37de713-c5fd-41ab-bf05-9badd980c927_772x838.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/e37de713-c5fd-41ab-bf05-9badd980c927_772x838.png
    bytes: 78812
    sha256: c22c0e8154aed6c221c0b2fa60ae79392697ecfdee4ab87544b9bcad23b5addf
  - file: 06-82727fdc-14d2-4aa5-90ab-806bb84507ab_552x544.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/82727fdc-14d2-4aa5-90ab-806bb84507ab_552x544.png
    bytes: 122221
    sha256: a757dd94898e3b5a97732accd3d13076e1072d7581efaacd6f0a6897b7248299
  - file: 07-759ec1ff-9201-4ef4-8e89-b991cdcf47ab_1234x510.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/759ec1ff-9201-4ef4-8e89-b991cdcf47ab_1234x510.png
    bytes: 131442
    sha256: 323e598e52bac4b0867e83d8b05934ac4f9f6f840c6051a0096f9a05307e3764
  - file: 08-fb1e5bbf-5bdf-4816-a39d-ba4d812c343a_960x742.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/fb1e5bbf-5bdf-4816-a39d-ba4d812c343a_960x742.png
    bytes: 90616
    sha256: 4adaa8d38cc9d57386a0ea0170612b863c45f8c91617a3c7b6451ec804d39649
  - file: 09-388bead8-db6e-43d9-a79a-f17b44361e4d_788x616.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/388bead8-db6e-43d9-a79a-f17b44361e4d_788x616.png
    bytes: 73536
    sha256: 481773e8a218cb0db78e1035a96e6bd499ad1066f26479fd47a4b60e549e2d93
  - file: 10-186140e8-93ed-4771-9499-4e771d078789_1470x528.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/186140e8-93ed-4771-9499-4e771d078789_1470x528.png
    bytes: 165757
    sha256: 254297a2cf99c86ed11c8553f457eb2dd406f3640f2bc854c6d1f826a95ca722
  - file: 11-70b819c2-0d04-4a50-b13e-e45620c6830e_396x388.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/70b819c2-0d04-4a50-b13e-e45620c6830e_396x388.png
    bytes: 53219
    sha256: 5650e36dfc481619e8375c9be97ad6c71452900081c8f335d8a79ee1c393fb89
  - file: 12-374a329c-55c7-4bb9-9c61-208717552e4d_1498x832.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/374a329c-55c7-4bb9-9c61-208717552e4d_1498x832.png
    bytes: 439406
    sha256: 1ace49258cb05f9a9dcaccb65c20981100bcb8ccedd587c2b7470692b1bcce33
  - file: 13-5e1cae3a-bf16-4e15-a00c-2167e332e2bf_1216x706.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/5e1cae3a-bf16-4e15-a00c-2167e332e2bf_1216x706.png
    bytes: 382665
    sha256: fa25376d6c2295e1cd3e9a0f70e1cdfd1fd176864c52f0bd661edb1edd2e271c
  - file: 14-cf58bb8f-7b5a-4e77-a840-081252c37bbd_602x382.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/cf58bb8f-7b5a-4e77-a840-081252c37bbd_602x382.png
    bytes: 72392
    sha256: f5490944b2ecd2b8ff1003f82afa3550ff4d5adab7ad6398852e7ec2daeccba1
  - file: 15-5a34488e-b21c-4298-a08a-42038269b5a9_842x310.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/5a34488e-b21c-4298-a08a-42038269b5a9_842x310.png
    bytes: 147482
    sha256: dc9fe03b08a7b24c6bfeec228fdb672b288fedc72e2588a41db5d4f24823690a
  - file: 16-7742775f-074f-46c8-8f51-adf3fc15b1e8_546x472.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/7742775f-074f-46c8-8f51-adf3fc15b1e8_546x472.png
    bytes: 190487
    sha256: 8f126af9dd2b4baba8b677335e26ac09e7c6fb314ce4b71fb3e4fd831201f405
  - file: 17-684fd2a7-5230-47eb-a3c4-9e5521665e92_1434x554.png
    original_url: https://substack-post-media.s3.amazonaws.com/public/images/684fd2a7-5230-47eb-a3c4-9e5521665e92_1434x554.png
    bytes: 364527
    sha256: 66f78b267836fc13dea1718e02dc23d6c9b1e56f237d010bd7d3a0aed0e071de
---

# [What the f*** is a semantic layer?](https://blog.dataengineerthings.org/what-the-f-is-a-semantic-layer-01aba6f7e964)

**Author:** Vu Trinh
**Publication:** Data Engineer Things
**Subtitle:** Is it just an add-on to your data platform?
**Published:** 2026-11-19
**Source:** https://blog.dataengineerthings.org/what-the-f-is-a-semantic-layer-01aba6f7e964
**Also published:** https://vutr.substack.com/p/free-what-the-f-is-a-semantic-layer
**Retrieved:** 2026-12-03 (Asia/Bangkok)

The body below is the author's article text, including in-article membership calls-to-action that appear in the Substack republication. Reader comments were not included.

> *To sustain my work, I’ve opened up paid membership. If you find value in what I do, I’d really appreciate it if you considered upgrading; it helps me keep this work going :d*
>
> *With only **$7/month (**billed annually**)**, you can access all the materials you need to grow from junior → senior DE.*
>
> - ***250+** deep-dive data engineering articles*
> - ***[practice-spark](https://spark.vutrinh.net/problems)**: **65 LeetCode-style problems** to practice **Spark SQL/DataFrame***
> - ***[learn-spark/dbt/airflow](https://learn.vutrinh.net/#tool)**: **CLI tools** to master **Spark/dbt/Airflow***
>
> [Upgrade with 7$/month](https://vutr.substack.com/subscribe?coupon=c08a9839&utm_content=222497839)
>
> - *If you’re a student with an education email, use this **[50% ANNUAL DISCOUNT](https://vutr.substack.com/subscribe?coupon=0b37c676)***
> - *If you’re a **Vietnamese user**, please DM me for an upgrade due to payment issues. As compensation for the inconvenience, you’ll get **50% OFF** the annual plan.*

---

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/01-7a0ec84d-a32d-4f6c-91d4-cd5a27942835_2000x1429.png)

---

# Intro

Some indispensable parts of any data platform include the lake, the warehouse, and the data pipeline…

But some parts just sound like marketing: the semantic layer used to be like that to me.

In 2022-2024, if I remember correctly, the semantic layer seemed to be everywhere.

But is the semantic layer just hype?

In this article, join me as we explore what the semantic layer is and how it has suddenly become a crucial part of today’s data platforms.

> ***Note**: This article won’t dive into any particular semantic layer solution on the market. What you gonna read is purely my thoughts, feel free to correct or give me feedback.*

---

# What problem does it solve?

Every data-driven company wants the power of data so it can make decisions based on its own data.

However, data can come from anywhere and is no longer limited to in-house OLTP systems as it was in the past.

Also, the data grows in both volume and variety; more decisions need to be made, more data needs to be stored, and more source data needs to be captured.

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/02-ea53c2ca-ba77-4c34-9a58-505ce5451394_1522x652.png)

The Table Count of a Fictional Company :D

The data warehouse is getting more complex.

Business users (or even data users) will struggle to “ask” for insights from the data warehouse without any “guidance”:

- Which tables have the information I need?
- How do I join them together?
- Do I need to perform any extra transformation?

If your company models data methodically and documents everything well, it saves time for people trying to figure it out.

That’s the ideal case.

What if the data warehouse is just a bunch of random tables connected in the ERD diagram? A tangled diagram will discourage anyone. In some cases, you should feel lucky because there is a diagram; I used to work in a company where we JOIN by… guessing and memorizing :d

—

So, there is a “vague” need to simplify the data warehouse.

That’s where the semantic layer comes in.

---

> *To sustain my work, I’ve opened up paid membership. If you find value in what I do, I’d really appreciate it if you considered upgrading; it helps me keep this work going :d*
>
> *With only **$7/month (**billed annually**)**, you can access all the materials you need to grow from junior → senior DE.*
>
> - ***250+** deep-dive data engineering articles*
> - ***[practice-spark](https://spark.vutrinh.net/problems)**: **65 LeetCode-style problems** to practice **Spark SQL/DataFrame***
> - ***[learn-spark/dbt/airflow](https://learn.vutrinh.net/#tool)**: **CLI tools** to master **Spark/dbt/Airflow***
>
> [Upgrade with 7$/month](https://vutr.substack.com/subscribe?coupon=c08a9839&utm_content=224243443)
>
> - *If you’re a student with an education email, use this **[50% ANNUAL DISCOUNT](https://vutr.substack.com/subscribe?coupon=0b37c676)***
> - *If you’re a **Vietnamese user**, please DM me for an upgrade due to payment issues. As compensation for the inconvenience, you’ll get **50% OFF** the annual plan.*

---

# What is it?

I don’t think there’s a standard definition for the semantic layer. Here is my take:

The semantic layer translates between the data and its users.

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/03-1174e744-4885-4272-9c09-a78541f154b1_1140x292.png)

It abstracts the complexity of insight extraction, exposing only understandable, business-friendly concepts.

When interacting with a semantic layer, users specify only “where they want to go,” and the layer determines the right “roads.” The layer seamlessly translates their intent into queries that deliver “User Active Count,” “Date,” and “Country.”

To do that, there are two typical processes in the semantic layer:

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/04-6512ae80-33aa-4491-919d-19967898dc69_496x348.png)

- **Declaration**: Admins (usually data engineers, analytical engineers, or data analysts) onboard “data assets” and their relationships, define calculations, and may perform lightweight transformations for metrics and dimensions. Each vendor has its own “model,” the specific syntax you use to define it. Here is an example from CubeJS:

  ![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/05-e37de713-c5fd-41ab-bf05-9badd980c927_772x838.png)

  [CubeJS official documentation](https://cube.dev/docs/product/data-modeling/overview).

- **Consumption**: Users navigate and select the desired metrics and dimensions exposed by the semantic layer (with more user-friendly names). The input is then converted into an SQL query that leverages the physical locations of data assets, their relationships, and other logic defined during the declaration stage. The SQL queries will be run on the configured database.

  ![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/06-82727fdc-14d2-4aa5-90ab-806bb84507ab_552x544.png)

In other words, the semantic layer automates most of the insight extraction process:

- Finding the related table from the requirement.
- Applying the SQL logic to these tables.
- Generating the SQL query and submitting it to the data warehouse.

---

# How does it compare to data modeling?

When the layer is at the peak of the hype, some suggest using a semantic layer to replace data modeling completely.

Ingest raw data, transform it a bit into some tables, then throw a semantic layer on top. Voila! You have the data warehouse.

Let’s dive into this idea.

—

I will borrow the data model definition from [Joe Reis](https://joereis.substack.com/p/my-definition-of-data-modeling-for):

> *A data model is a structured representation that organizes and standardizes data to enable and guide human and machine behavior, inform decision-making, and facilitate actions.*

When you do the data modeling, you have the guidance:

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/07-759ec1ff-9201-4ef4-8e89-b991cdcf47ab_1234x510.png)

- Which data will be collected? Source X? Source Y? Extract all the fields, or just five?
- Which entities are there? User? Device? Subscription Package?
- What is the relationship between them?
- How do you calculate a metric?
- Which constraints and business rules does this table have?
- …

It facilitates communication between the data and business teams and guides how the organization transforms, organizes, and serves data.

—

On the other hand, the semantic layer doesn’t guide you through the whole data lifecycle.

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/08-fb1e5bbf-5bdf-4816-a39d-ba4d812c343a_960x742.png)

It is a “translator” between the data system and the data client.

—

Recall that a semantic layer has two stages: **declaration** and **consumption**.

The performance and usability of the consumption stage depend on the declaration stage, as it uses the information defined there to resolve physical table locations, define join logic, push down filters, and enforce security.

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/09-388bead8-db6e-43d9-a79a-f17b44361e4d_788x616.png)

The declaration stage, in turn, depends on how your company stores and organizes data.

And guess what controls how data is stored and organized?

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/10-186140e8-93ed-4771-9499-4e771d078789_1470x528.png)

**Data modeling.**

With a clean data model, you can easily determine:

- How to calculate a metric
- How to find a piece of contextual information
- How to join table A, table B, and table C

You already know how to do these things without a semantic layer.

The layer’s role becomes clearer: to abstract data assets and the methods used to extract them, processes that are already guided by the underlying data modeling.

If your data modeling can’t guide these processes, or if you don’t have data modeling at all, your semantic layer will be a mess, too.

It might work fine at the beginning when you have only one or two tables.

But as the business scales to hundreds of tables, problems start to appear.

Which way of calculating a metric is correct (inconsistency)? Which table should be used to retrieve a piece of information (redundancy)? How should two tables be joined (ambiguity)?

You are forcing the semantic layer to handle the following in the declaration stage:

- **Enforcing consistency:** You must choose a single approach to calculate a metric, which may not be agreed upon by all users.
- **Resolving redundancy:** For example, a contextual attribute like “country” may appear in multiple tables. Which table should I choose to back the “country” concept?
- **Resolving ambiguity:** You have to explicitly define primary keys and foreign keys to enable correct table joins, while your tables don’t actually have them.

Handle these in the data model.

The semantic layer should serve as a lightweight abstraction, not bear the heavy responsibility of determining how your company’s data is organized.

—

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/11-70b819c2-0d04-4a50-b13e-e45620c6830e_396x388.png)

If you come to the semantic layer hoping it will resolve an existing mess, you’ll only end up with another mess.

When your organization’s data system is hard to maintain, produces inconsistent results, and contains redundant entities, focus first on data modeling.

In my experience, fixing that foundation solves 80-90% of the problems.

You know you’re doing right when users can confidently examine the model and extract the information, metrics, and dimensions they need on their own.

Only then does it make sense to add a semantic layer to simplify the data consumption?

---

# Why does it really matter now?

So, the semantic layer is just an interface; what is the big deal?

It’s getting more attention now because we have new data customers: the AI agents.

Set it up correctly, and the semantic layer will enable self-service for even non-technical users.

That self-service capability (accidentally?) is what AI agents love.

—

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/12-374a329c-55c7-4bb9-9c61-208717552e4d_1498x832.png)

AI models are getting smarter, and people are starting to use them to make the dream of “using natural language to extract insight from data” come true.

No more looking for tables in the ERD diagram and no more writing SQL queries.

People want these models to understand the data system, generate the SQL queries, and answer their questions just like a data analyst. However, getting AI models to accept natural-language input and generate reliable SQL queries isn't easy.

With humans, that process looks like this:

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/13-5e1cae3a-bf16-4e15-a00c-2167e332e2bf_1216x706.png)

- We begin with the business question, the natural language query: for example, all countries with sales greater than 10,000 on Independence Day.
- Entities pop up in our head: the countries, the sales, the context (Christmas), and the condition (greater than 10,000).
- We find the relevant tables, columns, and records. The human interpretation is essential here: which kind of sales (assume the company has more than one product), and what date is Independence Day? (This varies by country.)
- We write SQL based on our understanding. We SELECT, JOIN, GROUP BY, WHERE…

We humans, despite knowing what we are trying to do, still face challenging problems in handling the “text-to-SQL “ process:

- **Natural language uncertainty**: It’s normal for us to say something and for others to understand it differently. This is called ambiguity. This can happen when a single word has multiple meanings, or when a sentence can be parsed in various ways. We can ask others, observe the context, or use our experience and understanding to resolve the ambiguity. Meanwhile, AI models might only have a natural-language query.

  ![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/14-cf58bb8f-7b5a-4e77-a840-081252c37bbd_602x382.png)
- **The database’s complexity**: lack of robust data modeling, complex relationships between tables, ambiguous columns, or multiple ways to calculate a metric. We might spend time asking for clarification, introducing bugs, and creating weird reports before learning how to do it right. An AI model, somewhere on the internet, knows nothing about your company’s data system. How could we expect it to do better?

  ![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/15-5a34488e-b21c-4298-a08a-42038269b5a9_842x310.png)
- **Text-to-SQL Translation**: Natural language is flexible, while SQL queries must follow strict syntax. SQL queries can also vary in syntax depending on the standard and the database implementation. We require queries to be executable, readable, optimized, and reliable. Placing this responsibility on AI models seems overwhelming, since they may return low-performance queries, hard-to-debug ones, inaccurate results, or multiple SQL queries for the same prompt.

But what if you gatekeep AI agents' warehouse access with a semantic layer?

![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/16-7742775f-074f-46c8-8f51-adf3fc15b1e8_546x472.png)

- When a user requests “total sales,” the AI doesn't need to infer or guess the logic; it can reference the predefined “Total Sales” metric in the semantic layer, which already contains the calculation. This limits the ambiguity.
- AI models don’t need to understand the database complexity anymore, as all the information they require is baked into the semantic layer, from the tables needed to the right way to join them. In other words, the semantic layer enriches an AI model with context.

  ![](../assets/what-the-f-is-a-semantic-layer-01aba6f7e964-2026-11-19/17-684fd2a7-5230-47eb-a3c4-9e5521665e92_1434x554.png)
- The semantic layer can now handle SQL generation end to end; the AI model’s role is to extract entities from the natural-language question and pass them to the semantic layer. It’s more robust than having the AI model generate the SQL query from scratch.

> ***Note:** Saying this does not mean that only a semantic layer can help your AI agents end-to-end. A robust semantic layer does help, but recall from the previous section that the quality of the semantic layer also depends on the data modeling.*

—

If you've read this far, you can probably tell why the semantic layer matters now. AI models are getting smarter; when you give them an analytical question and ask them to find all the information themselves, they still have a very high chance of doing well.

But with a semantic layer, it is like a shortcut. No more looking around, overthinking, or writing the query themselves; AI models can answer faster, cheaper (using fewer tokens), and more reliably.

---

# Outro

In this article, I discuss what a semantic layer is, why it matters, compare it with data modeling, and show how it could help AI agents answer analytical questions.

Thank you for reading this far.

See you in my next article.
