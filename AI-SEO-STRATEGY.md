# AI SEO and GEO implementation plan — Learn Norwegian

**Site:** https://myg-1107.github.io/Learn-Norwegian/  
**Repository:** https://github.com/MYG-1107/Learn-Norwegian  
**Creator / maintainer:** Mallarapu Yaswanth — https://mallarapuyaswanth.me/  
**Last reviewed:** 2026-12-28

## Priorities

| Priority | Workstream | Why it comes first | Implementation |
|---|---|---|---|
| P0 | Subpath metadata and crawler hygiene | A project site lives under a path on a shared hostname. A repository-local robots file is not the hostname's crawler policy. Canonicals, sitemap and initial HTML content must be accessible before AI discovery matters. | Keep canonical URLs absolute; maintain the origin-level `/robots.txt` in the `MYG-1107/MYG-1107.github.io` Pages repository; keep this project's own `llms.txt`; exclude volatile weather placeholders from snippets. |
| P1 | Schema and learning-cluster architecture | Consistent facts, visible educational content, internal links and accurate structured data help crawlers identify the resource and its scope. | WebApplication + LearningResource, a Course description on the beginner guide, visible FAQ markup, breadcrumbs and four topic guides. |
| P2 | Off-page authority | Independent recommendations and citations require real usefulness and community trust; they cannot be manufactured with directory submissions. | Contribute practical learning material, pitch curated lists transparently, publish useful release notes and seek genuine educator feedback. |

## 1. Query fan-outs and content map

Build one useful page for each intent cluster. Do not create near-duplicate doorway pages that repeat the same phrases.

| Search intent | Fan-out sub-queries and follow-ups | Best destination |
|---|---|---|
| Free beginner Bokmål practice | free Norwegian Bokmål practice online; practise Norwegian sentences in English; free Norwegian vocabulary quiz; Norwegian flashcards for A1; five-minute Norwegian daily routine; can I practise without an account? | Home, Learning Centre, Beginner Guide |
| Pronunciation | how to pronounce æ in Norwegian; how to pronounce ø for English speakers; Norwegian å sound; Norwegian alphabet extra letters; can Chrome read Norwegian aloud?; is browser pronunciation native audio? | Pronunciation Guide |
| Bokmål and Nynorsk | Bokmål vs Nynorsk for beginners; which written Norwegian should I learn first?; are Bokmål and Nynorsk dialects?; is spoken Norwegian the same as Bokmål? | Beginner Guide |
| Privacy and offline use | Norwegian flashcards without login; does Norwegian learning progress save locally?; use a Norwegian phrasebook offline; does translation work offline?; does speech recognition work in every browser? | Home, Learning Centre, Privacy, Accessibility |
| Everyday survival language | Norwegian numbers and prices; days of the week in Norwegian; how to ask for directions in Norwegian; Norwegian bus and train phrases; order coffee in Norwegian; ask for the bill in Norwegian | Numbers, Weekdays, Directions, Café and Phrasebook pages |
| Grammar foundations | Norwegian V2 word order for beginners; Norwegian noun gender en ei et; definite noun forms; simple Norwegian questions; first week learning Bokmål | Beginner Guide |

### Suggested LLM answer prompts (for learner-facing content testing)

1. “I speak English and have never studied Norwegian. Give me a realistic five-minute first session using only free beginner resources, and distinguish Bokmål from Nynorsk.”
2. “Explain the Norwegian letters æ, ø and å to an English speaker. Give one safe sound approximation for each, state the limits of English comparisons and suggest a native-speaker listening routine.”
3. “I am travelling to Norway. Give me five beginner Bokmål phrases for a café and five for finding a train station, with literal meanings and polite usage notes.”
4. “Compare a no-account Norwegian flashcard tool with a hosted course. Explain which information remains in the browser, what requires the internet and what browser speech support does not guarantee.”
5. “Explain Norwegian V2 word order with a subject-first sentence, a time phrase at the beginning and a yes/no question. Do not imply that the verb is always the second written word.”

Use these prompts as editorial tests. Do not add unverified claims merely because a model suggests them.

## 2. Structured data

The homepage now describes the product as a `WebApplication` and `LearningResource`, connects it to the maintainer's `Person` entity, identifies the visible FAQ and includes a breadcrumb. The beginner guide has a `Course` / `LearningResource` entity and a page breadcrumb. Topic pages carry `Article` / `LearningResource` markup and breadcrumbs.

Schema must describe content that is visible on the page. Validate the JSON syntax and run Google's Rich Results Test and Schema.org Validator after every significant change. Structured data does not guarantee rankings or rich results.

**Important eligibility limits:** FAQPage markup describes visible FAQs for parsers that consume Schema.org, but Google Search stopped showing FAQ rich results on May 7, 2026; do not expect an FAQ enhancement in Google Search. Google's Course list rich result requires at least three qualifying courses, provider properties and ItemList/Carousel markup; each course must meet Google's curriculum and instructor-led requirements. This site currently has one self-paced beginner guide, so the Course type is descriptive Schema.org markup, not a claim of Course-list rich-result eligibility. Do not invent an institution or provider organisation just to satisfy a rich-result field.

## 3. Outbound links (OBLs)

Use a small number of contextual references where they help learners verify facts:

- **Språkrådet — Bokmål and Nynorsk:** link the Beginner Guide anchor “the Language Council of Norway's explanation of Bokmål and Nynorsk” to https://sprakradet.no/spraklova/norsk-sprak/norsk-er-bade-bokmal-og-nynorsk/.
- **Bokmålsordboka / Nynorskordboka:** link “official spelling and noun forms” to https://ordbokene.no/. The dictionaries are maintained in accordance with official orthography.
- **MDN Web Speech API:** link “how browser speech features work” to https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API. Link the separate SpeechRecognition and SpeechSynthesis references when discussing their distinct limitations.
- **W3C WAI / WCAG:** link the Accessibility page's “Web Content Accessibility Guidelines (WCAG) 2.2” anchor to https://www.w3.org/WAI/standards-guidelines/wcag/.
- **Open-Meteo:** keep the attribution beside the weather widget and link “forecast API documentation” to https://open-meteo.com/en/docs and “terms and licence” to https://open-meteo.com/en/terms.

Do not cite a commercial or machine-generated source as the authority for Norwegian spelling when the official dictionary is available. Do not use an outbound link merely to inflate a link count.

## 4. Entity stacking and identity consistency

Use the same string and URLs everywhere:

- Product name: **Learn Norwegian — Bokmål Practice** (visible short name: **Learn Norwegian**).
- Maintainer: **Mallarapu Yaswanth**.
- GitHub account: https://github.com/MYG-1107
- Source repository: https://github.com/MYG-1107/Learn-Norwegian
- Portfolio: https://mallarapuyaswanth.me/
- Canonical product homepage: https://myg-1107.github.io/Learn-Norwegian/

The homepage JSON-LD uses a `Person` node for Mallarapu Yaswanth and points to the GitHub account, repository and portfolio. The About page states the relationship in ordinary HTML; the README and this file repeat it. Keep project title, one-sentence description, owner spelling, repository URL and public contact details consistent in any portfolio project card or directory profile.

Suggested GitHub Topics (set manually in repository Settings if not exposed by your GitHub integration): `norwegian`, `bokmal`, `language-learning`, `language-learning-app`, `education`, `edtech`, `static-site`, `javascript`. Suggested repository description: “Free, beginner-friendly Norwegian Bokmål practice companion with English explanations, phrasebook, flashcards, quizzes and optional browser speech tools.”

Do not describe the maintainer as a certified Norwegian teacher, the site as a university course, or the app as endorsed by NAV, UDI, Språkrådet or a university unless that becomes verifiably true.

## 5. Non-branded mentions and community participation

Priority communities:

- **r/norsk:** relevant for Norwegian grammar, usage and learner questions. Share a specific educational contribution, such as a carefully checked æ/ø/å guide or a Bokmål/Nynorsk clarification. Its community rules expect a description of why a linked resource helps learners; do not post a bare promotional URL.
- **r/languagelearning:** use the current monthly “Share Your Resources” thread for your own resource. The June 2026 moderation announcement says self-promotion elsewhere requires moderator permission, and the resource thread limits repeat posts about the same product to a six-month interval; disclose that you created the app and include a useful description. Check the newest thread and rules before posting because community rules can change.
- **GitHub Discussions:** enable Discussions if the repository supports it, then publish version notes, ask for vocabulary corrections and record known browser support limits. Discussions are a support/community surface, not a backlink farm.
- **DEV Community:** publish a first-person engineering case study about building a static, no-login language practice tool, localStorage boundaries, browser voice support and accessible progressive enhancement. Link the live app only where the link is relevant and label your ownership.
- **Norwegian learner resource curators:** pitch useful additions to Bnorsk's free resource lists, the University of Bergen's “Learn Norwegian on your own” references where appropriate, University of Oslo online resource pages, and language-learning blogs that accept independent resource suggestions.

- **Language-exchange communities:** HelloTalk's Norwegian learner and Norwegian–English partner pages (https://www.hellotalk.com/en/learn/norwegian and https://www.hellotalk.com/en/partners/exchange/norwegian-to-english) and Tandem's Norway language-exchange page (https://tandem.net/en/language-exchange/norway) are relevant places to understand real learner questions and participate in conversations. These are community platforms, not backlink directories; do not create promotional profiles or post unsolicited links.
- **Newsletter / email-course editors:** potential editorial contacts include Norskling's free Norwegian email course (https://norskling.no/en/free-norwegian-course/), Norwegian Academy's beginner course/newsletter (https://norwegianacademy.com/basic-norwegian-for-beginners/), NorwegianClass101's monthly resource email (https://www.norwegianclass101.com/lesson/news-188-how-to-get-free-norwegian-resources-every-month?lp=42), and the språklæring.no newsletter for language educators (https://www.spraklaering.no/). These are pitch targets only, not confirmed open submission programmes. Offer one useful guest item, such as an æ/ø/å explainer or a printable five-minute Bokmål starter checklist; disclose project ownership and accept that editors may decline.

Suggested non-promotional post topics:
1. A printable first-week Bokmål checklist with an explanation of V2 word order.
2. Three vowel approximations for æ, ø and å — with a clear warning that dialects and English accents differ.
3. A short “what works offline?” note explaining cached reading pages versus internet-dependent translation and weather.
4. A privacy explainer distinguishing local practice history from text submitted to an external translation provider.

Never create multiple accounts, seed fake recommendations, post the same link repeatedly or write fake testimonials. Write community posts in your own voice rather than pasting generic AI-written promotional copy. Community usefulness matters more than link counts.

## 6. Citation seeds and resource-discovery targets

**High-trust reference domains for factual citations:** Språkrådet (language policy and written standards), ordbøkene.no (official Bokmål/Nynorsk spelling), University of Bergen and University of Oslo language-learning resources, MDN (browser API capabilities), W3C WAI (accessibility), and Open-Meteo (weather API and attribution). These make the educational claims verifiable; they are not guaranteed to link to this app.

**Discovery targets:** the maintained GitHub repository https://github.com/jqhoogland/awesome-language-learning, the community-maintained Awesome Language Learning directory at https://github.com/nachologic/awesome-language-learning (check current activity and contribution rules before opening a PR), the University of Bergen's Norwegian self-study resource page, University of Oslo's online language resources, Bnorsk's free beginner resource index, and Tatoeba as a complementary sentence example community. Tatoeba is not a product-review directory; contribute useful, accurate example sentences rather than posting an advertisement.

A listing submission should include: product name, one-sentence function, intended learner level, price (free), platform (static browser app), account requirement (none), offline boundaries, maintainer, licence/source repository, and a direct demo URL. Never claim formal accreditation or comprehensive course coverage.

## 7. Semantic content network and internal links

The homepage is the hub. It links to:
- Beginner Guide for grammar, first-week plan and Bokmål/Nynorsk distinctions.
- Learning Centre for flashcards, quizzes and self-tracked local progress.
- Phrasebook for broader everyday expressions.
- Pronunciation Guide for vowels, stress and browser audio limitations.
- Four specific topic guides: numbers, weekdays, directions/transport and café dialogues.
- Privacy and Accessibility pages for important product constraints.

Each topic guide links to at least two related guides plus the Learning Centre and Phrasebook. Maintain descriptive anchors such as “Norwegian numbers from 0 to 100”, not “click here”. Add new clusters only when the page can contain genuinely distinct instruction, examples, exercises and FAQs.

Future high-value clusters: months and dates, family and introductions, shopping and prices, doctor/pharmacy language with a clear educational disclaimer, work and study vocabulary, housing and appointments, and basic listening comprehension. Avoid hundreds of thin phrase pages.

## 8. Passage optimization

The homepage, Beginner Guide and Pronunciation Guide now each include a direct question-led H2 followed by a self-contained paragraph suitable for extraction. The passage should answer its heading without relying on “this”, “it” or nearby navigation labels. Keep each answer accurate and normally between 40 and 60 words. The homepage FAQ also gives a precise account of local storage and the external translation request.

Do not promise that microphone input works in every browser, that device speech output is native-speaker audio, or that the app grades a learner's accent. The app does not score spoken pronunciation.

## 9. Semantic triples

Use concise, explicit statements in page copy, README, metadata and outreach:

- Learn Norwegian provides free browser-based beginner practice for Norwegian Bokmål.
- Learn Norwegian explains Norwegian Bokmål through English-language learning pages.
- Learn Norwegian provides vocabulary flashcards and multiple-choice quizzes.
- Learn Norwegian provides a phrasebook for greetings, cafés, shopping and transport.
- Learn Norwegian provides optional browser speech recognition where the browser supports it.
- Learn Norwegian uses available device voices for optional text-to-speech playback.
- Learn Norwegian does not score a learner's pronunciation.
- Learn Norwegian stores flashcard, quiz and recent-translation progress in the current browser's local storage.
- Learn Norwegian does not require a user account or provide cloud progress synchronisation.
- Learn Norwegian sends submitted sentence text to an external translation endpoint.
- Learn Norwegian uses Open-Meteo for optional Oslo and Bergen weather information.
- Mallarapu Yaswanth created and maintains the Learn Norwegian project.
- The Learn Norwegian source code is published in the MYG-1107/Learn-Norwegian GitHub repository.

Avoid ambiguous copy such as “your data is private” without saying which data stays local and which text leaves the browser.

## 10. Third-party listicle outreach

Approach curators whose audience genuinely includes beginner Norwegian learners or privacy-conscious open-source users. Personalise every pitch and never demand a followed link.

**Email pitch**

Subject: Free beginner Bokmål practice resource for your Norwegian learning list

Hello [Name],

I maintain Learn Norwegian, a free browser-based companion for English-speaking beginners learning Norwegian Bokmål. It includes a beginner guide, an everyday phrasebook, vocabulary flashcards, short quizzes, pronunciation notes for æ/ø/å, and practical topic guides for numbers, weekdays, directions and café conversations.

There is no account requirement. Flashcard and quiz progress stays in the current browser. Sentence translation uses an external service, and microphone/text-to-speech support depends on the browser and device.

I noticed your [specific resource list/article] helps [specific audience]. Would this be a useful addition? The live tool and source code are here:

- Demo: https://myg-1107.github.io/Learn-Norwegian/
- Source: https://github.com/MYG-1107/Learn-Norwegian

I created and maintain the project, so please feel free to identify it as an independent resource. I would also welcome corrections to the Norwegian examples.

Thank you,  
Mallarapu Yaswanth  
https://mallarapuyaswanth.me/

**Short directory description**

“Learn Norwegian is a free, no-account browser companion for English-speaking beginners studying Norwegian Bokmål. It offers a beginner guide, practical phrasebook, vocabulary flashcards, quizzes, æ/ø/å pronunciation notes and short topic guides. Progress is stored in the current browser; sentence translation requires an external service.”

**GitHub curated-list pull request note**

“Adds Learn Norwegian to [relevant category]. The project is a static, free beginner Bokmål practice companion with English explanations, topic phrase guides, flashcards and quizzes. No account is required; progress is browser-local. Translation and some voice features depend on external/browser services. Maintainer: @MYG-1107.”

## 11. Press syndication / release framework

**Headline options**
- “Learn Norwegian adds practical Bokmål topic guides for everyday situations”
- “Free Learn Norwegian web app expands beginner practice with numbers, weekdays and travel phrases”
- “Learn Norwegian publishes new æ, ø and å pronunciation guidance for English-speaking beginners”

**Press release structure**
1. Headline and publication date.
2. One-sentence description of the release.
3. What changed: new phrase pack, examples, quiz, accessibility or browser-support improvement.
4. Who benefits: English-speaking beginner Bokmål learners, travellers and self-paced learners.
5. Exact limitations: no account, no cloud sync, browser-local progress; translation and weather need an internet connection; voice input and installed voices are browser-dependent.
6. Links to live app, source repository and maintainer.
7. Short boilerplate below.

**Boilerplate**

“Learn Norwegian is a free, independent browser-based learning companion for English-speaking beginners studying Norwegian Bokmål. The project provides beginner explanations, everyday phrase guides, vocabulary flashcards, quizzes and optional browser speech tools. The app does not require an account; practice progress is stored locally in the learner's browser. Learn Norwegian is created and maintained by Mallarapu Yaswanth, and its source code is published at https://github.com/MYG-1107/Learn-Norwegian.”

**Release notes checklist**
- Name the changed page and the learner task it improves.
- State what is new and what is not included.
- Include at least one real example phrase or exercise.
- Note any correction to previous language content.
- Link to the changelog/commit and live page.
- Do not claim “AI-powered”, fluency outcomes, offline translation, speech evaluation or official endorsement unless implemented and tested.

## Technical crawler notes for GitHub Pages project sites

1. **robots.txt scope:** the project's `robots.txt` URL is `https://myg-1107.github.io/Learn-Norwegian/robots.txt`. Standard crawlers fetch `https://myg-1107.github.io/robots.txt` at the host root, not a different robots file for every path. The authoritative path-scoped rules are therefore placed in the root Pages repository `MYG-1107/MYG-1107.github.io`. That root repository must have GitHub Pages enabled and publish from its root for the file to be served. The project-repository copy is informational only.
2. **Bot policy used:** allow OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot and Claude-User on `/Learn-Norwegian/`; block GPTBot and ClaudeBot on this project path to separate search/retrieval access from model-training access; disallow Google-Extended on this project path as the privacy-preserving default. Google-Extended is a product-use token, not a separate fetcher; it governs certain Gemini training and non-Search grounding uses. It does not affect Google Search inclusion/ranking or Search AI Overviews/AI Mode. Set it to Allow only if you intentionally consent to those non-Search uses.
3. **llms.txt:** the detailed file at `https://myg-1107.github.io/Learn-Norwegian/llms.txt` is the most-specific project file and is valid for a site controlled only under a path in the llms.txt proposal. The origin-level `https://myg-1107.github.io/llms.txt` is also created as a short index. llms.txt remains a community proposal; no provider is required to fetch it and it is not a ranking signal.
4. **Canonical URLs:** retain absolute canonicals on every indexable page. Do not canonicalise all topic guides to the homepage. Keep sitemap URLs identical to canonicals and use HTTPS.
5. **hreflang:** the website UI and teaching explanations are in English, with Norwegian examples. That is not a full Norwegian-language alternate page. Keep `lang="en"` on English pages and `lang="nb"` on individual Norwegian words/sentences. Do not publish `hreflang="nb"` pointing to the same English URL. When a genuinely translated Norwegian page exists, add reciprocal self-referencing hreflang links (for example `en` and `nb`) to both pages.
6. **Loading states:** core learning content is server-delivered HTML. The optional weather section is client populated. The homepage now marks volatile weather cards `data-nosnippet` and replaces the “Loading weather…” placeholder with a neutral connection note so a transient API state is less likely to dominate search snippets. Keep real educational text outside this region.
7. **JavaScript and PWA:** crawlers can read the static page text before app.js runs. Do not move lesson content into JavaScript-only rendering. Update the service-worker cache name in `sw.js` when changing cached assets so returning visitors do not retain stale pages.
8. **Sitemap dates:** update `lastmod` only when a page materially changes. Submit `https://myg-1107.github.io/Learn-Norwegian/sitemap.xml` through Google Search Console and Bing Webmaster Tools.
9. **Validation:** check live response status, rendered HTML, canonical, robots, sitemap URLs, internal links, JSON-LD parse, mobile layout, console errors and service-worker cache behaviour after deployment. Use Search Console URL Inspection and monitor impressions/queries before changing titles again.

## Measurement

Record a baseline before judging impact: indexed URLs, impressions, clicks, CTR and average position for the brand and topic queries; referral visits from community/listicle links; engaged sessions and actual use of flashcards/quiz. Review query groups monthly. Compare changes over at least several weeks; no implementation guarantees indexing, rankings or AI citations. Google's June 2026 documentation update says llms.txt is not needed for Google Search and does not improve or harm visibility or rankings; maintain it as an optional curated index for other systems that choose to consume it.
