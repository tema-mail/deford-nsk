# Skulptor case: site visibility for AI crawlers, hosting & Agent Ready | Semantica AI

- description: AI cited an aggregator instead of the clinic site: AI-crawler blocking at the host, Agent Ready diagnostics, and outcomes in Perplexity and Gemini.

[A[/cases]] Back to cases
April 2026
7 min
# Skulptor case – fixing website visibility for AI crawlers
Why AI cited third-party prices instead of yours: the Skulptor dental clinic case
Client: Skulptor Dental Clinic
Region: Omsk, Russia
Website: https://skulptor-omsk.ru/
When someone asks an AI to compare prices for a service, they expect current data. What happens if the model literally cannot reach the provider’s website? It finds whoever will let it in: an aggregator. And it cites them. That is not a content problem or a schema problem. It is AI-crawler blocking at the hosting layer – exactly what we saw working with Skulptor dental clinic.

---

## Symptom: the models knew the clinic – except the right prices
The clinic had a concrete, measurable symptom: on prompts asking to compare prices – “wisdom tooth removal”, “all-on-4 implants”, “affordable dentist Omsk” – models either skipped Skulptor entirely or quoted prices from the 32top.ru aggregator. Not the official site, but an aggregator where the price list could quietly lag by months.
[IMG] Semantica AI: Perplexity report for an Omsk tooth-extraction prompt – price table, sentiment, and sources; Skulptor’s simple extraction cell reads “Not specified directly” | /skulptor/perplexity-skulptor-symptom-dashboard.png
[IMG] Cross-model comparison for “help me compare extraction prices in Omsk”: Gemini surfaces prices from aggregators (32top.ru, prodoctorov.ru); Skulptor is shown as 780 RUB – a number that does not match the clinic site | /skulptor/gemini-skulptor-omsk-compare.png
For a business competing partly on price, that is direct loss: a prospective patient saw a number they should not have seen.

---

## First hypothesis: content or competitors
We started with the obvious. Competitor prices were not lower than the client’s. The clinic page was indexed; the HTML was clean and looked fine technically. The natural next step was schema markup so structured data could help models read the price list.
We shipped markup. Page quality clearly improved and tools reflected it. AI answers still did not change: the aggregator remained the source.
The first hypothesis did not hold. We had to go deeper.

---

## Second hypothesis: testing crawl behavior directly
The next step was to ask the model explicitly to work from the client’s site. A direct instruction: “take prices from this page.” Perplexity confidently said it used only the page from the prompt, yet citations still showed 32top.ru.
[IMG] Perplexity replying to “return their prices as a table – skulptor-omsk.ru/prajs/”: it builds a “Skulptor price list” table, but the numbers do not match the actual page | /skulptor/perplexity-prices-table-attempt.png
[IMG] Perplexity “10 sources” panel: skulptor-omsk.ru pages are mixed with 32top.ru | /skulptor/perplexity-sources-aggregator.webp
[IMG] User push-back: “those are 32top.ru prices, I need them ONLY from skulptor-omsk.ru/prajs/!” – the model concedes that 32top was used as a reference | /skulptor/perplexity-claims-uses-site.webp
[IMG] After “no, you are lying” Perplexity walks through the price page HTML (price-row, schema.org/Service) and rewrites the prices to match the actual site content | /skulptor/perplexity-html-discussion.webp
Anyone who works with retrieval in language models knows this pattern: when the crawler cannot fetch the page, the model falls back to whatever sources are available and behaves as if everything is fine. From its perspective it is – it found an answer, just not in the right place.
The symptom was obvious: the crawler could not reach the site. We ran diagnostics with Semantica AI’s Agent Ready check.
[IMG] Agent Ready (skulptor-omsk.ru): Score 50/100, FAILED – HTTP 503 for GPTBot, PerplexityBot, ClaudeBot, Google-Extended, YandexBot, and Grok | /skulptor/agent-ready-failed.webp
The check showed HTTP 503 for every major AI bot: GPTBot/1.3 (ChatGPT), PerplexityBot, ClaudeBot/1.0 and Claude-SearchBot/1.0, Google-Extended (Google AI Overview / Gemini), YandexBot (Alice / Yandex AEO), Grok. Full coverage: none of the primary AI crawlers received the page body.

---

## Root cause: the host treated AI crawlers as a threat
When a browser opens a page, it sends the server a detailed calling card: which browser, which OS, where the request came from, what content type it expects, and a dozen other technical parameters – HTTP headers. A real Chrome on Windows sends the full set – something like “I am Chrome 147 on Windows, I want HTML, the request came straight from the address bar.” Bots do not. They arrive with minimal headers, often from foreign IPs, and give themselves away on the first request.
The clinic’s host tuned protection to that pattern: foreign IP plus incomplete headers equals unwanted traffic – block. The server responded, but returned an empty stub instead of real content.
The host applied that rule broadly, without nuance, and all AI crawlers were caught in the net.

---

## Fix: one support ticket to the host
The culprit was clear. We opened a ticket explaining that AI search bots were being blocked by pattern filters and access needed to be opened for the client’s site.
The host explained the block as a reaction to a wave of DDoS attacks; legitimate crawlers were caught in the same shield. After the ticket, access was opened.
A new Agent Ready run showed the shift: HTTP 503 remained only for GPTBot and ClaudeBot – training crawlers, where blocking is less critical for live answers. Retrieval-oriented crawlers for Perplexity, Gemini, and others could reach the site.
[IMG] Hosting support reply: such bots cause server load and are blocked by default web-server settings; they offer to allow GPTBot for skulptor-omsk.ru | /skulptor/hosting-support-response.webp
[IMG] Agent Ready (skulptor-omsk.ru): Score 86/100 after hosting change – HTTP 200 for PerplexityBot, ChatGPT-Search, Google-Extended, YandexBot and other retrieval bots | /skulptor/agent-ready-fixed.webp

---

## Outcome: the next day
Perplexity returned a price table that matched the site almost one-to-one – structure, rows, numbers.
[IMG] Perplexity: price table aligned with skulptor-omsk.ru | /skulptor/perplexity-prices-from-site.webp
On “recommend an affordable clinic for all-on-4 in Omsk”, Gemini quoted Skulptor’s price list directly from the site, not from an aggregator.
[IMG] Gemini: Skulptor block with All-on-4 package price range | /skulptor/gemini-skulptor-allon4.webp
What several rounds of content and schema work had failed to fix was resolved with one hosting support request.

---

## What this means for GEO
This case exposes a blind spot in many GEO and AEO strategies: checking whether AI bots can crawl your site is rarely treated as a top priority – even though the logic is the opposite. If the crawler cannot enter, everything else is pointless.
Crawlability is not a one-off check; it needs ongoing monitoring. Hosts may tighten rules after DDoS, policy updates, or incidents. AI crawlers are more aggressive than classic search bots and more often hit broad filters because they are not on most hosts’ allowlists yet.
When a source is unreachable, the model does not surface the problem. It does not say “site unavailable”; it silently pulls the next available source and answers confidently. That makes diagnosis hard without specialized tools.
Consistency across sources matters. Even after crawlability is restored, make sure aggregator prices do not diverge from your site. If the model sees conflicting data across several “trusted” sources, it may drop the brand entirely to avoid giving the user wrong information.

---

## Takeaway
GEO starts with a simple question: can AI actually read your site? If not, you are optimizing something the model will never see.
Checking availability for AI crawlers is step zero before any other work on visibility in generative search.
Agent Ready in Semantica AI docs

## Check your site
See whether AI crawlers can reach your site and how models portray you – with Semantica AI tools.
[A[https://app.ai-semantica.com/]] Start check