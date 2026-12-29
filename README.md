<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Omar Ashraf. I solve production problems in AI platforms. Working toward AI architecture.">
</picture>
</p>

I'm an engineer in Cairo. I find out why AI platforms fail in production, fix them, and use what I learn to design them better.

I work on the layer between applications and AI models: the gateway, its data and the workflows around it. I do that from a DevOps role on AWS, and I'm an AWS Certified Solutions Architect. Before engineering I spent three years in business development, so I also ask what a design costs and who it helps.

## One private gateway for every AI model

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gateway-dark.svg">
  <img src="assets/gateway-light.svg" width="100%" alt="Simplified diagram. Apps call a LiteLLM gateway that runs in two availability zones inside a private network, with PostgreSQL and Redis behind it. The gateway calls the AI models.">
</picture>
</p>

Chat, voice, workflows and internal tools reach their models through one LiteLLM gateway. I moved it to private AWS compute, and the apps kept their keys and endpoint.

Three design decisions behind that platform work:

- **One service or several:** I tested splitting the gateway. The failing report would still have shared one database, and the split added routing to maintain, so it stayed one service in two zones.
- **ECS or EKS:** I designed the Kubernetes option in Terraform and priced it. ECS already covered scaling and availability, so we stayed.
- **Keeping n8n responsive:** I separated the editor from the heavy jobs. Workers take jobs from a Redis queue, and we add workers as load grows.

These are the questions I want to spend my career on: how AI systems should be built, what they should cost, and what happens when a part of them fails.

## The query worked. The page returned HTTP 500.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/result-dark.svg">
  <img src="assets/result-light.svg" width="100%" alt="Query result size on a test copy: 423 MiB before, 40.2 MiB after, 90.5% less data.">
</picture>
</p>

**Symptom:** LiteLLM's Tag Usage page failed on long date ranges, yet its SQL finished when I ran it directly.

**Clue:** A longer timeout only changed the error, so I measured how much data the query returned.

**Finding:** Applications were sending unique IDs as tags. Those rows were about 85% of the table.

**Fix:** We moved them to an archive table and kept the cost history. On the test copy, the page then opened in 34 seconds.

**Still open:** I couldn't prove why the Prisma engine exited. New ID rows also keep arriving until the applications change.

**[Read the full investigation](https://medium.com/@omar-ashraf/the-sql-query-worked-litellm-still-returned-http-500-dfb540219094)** or run the check from [my LiteLLM discussion](https://github.com/BerriAI/litellm/discussions/62386).

## Talk to me

If your AI platform is failing in a way you can't explain, message me on [LinkedIn](https://www.linkedin.com/in/omar-ashraf-a98b3a213/). I write up what I find on [Medium](https://medium.com/@omar-ashraf).
