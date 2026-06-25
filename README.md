[Government Contract Awards Scraper](https://apify.com/parseforge/government-contract-awards-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# Government Contract Awards Scraper

> 🕒 **Last updated:** 2026-05-05

Find and analyze US federal government contract awards instantly. This tool connects directly to USAspending.gov, the official source for all federal contract data. Search by agency, industry code, keyword, date range, and award value to uncover government spending opportunities and competitive intelligence.

Perfect for contractors, businesses, researchers, and government analysts who need accurate, up-to-date contract award information without manual searching or outdated databases.

## What Does It Do

- **Award ID** - Unique government identifier for each contract award, enabling precise tracking and reference
- **Recipient Name** - Official contractor or vendor name receiving the award, essential for competitive analysis
- **Award Amount** - Total contract value in USD, critical for financial planning and opportunity sizing
- **Awarding Agency** - Department or federal agency issuing the contract, helping identify key customers
- **Award Description** - Detailed scope of work and contract purpose, revealing what services or products are needed
- **Award Type** - Classification (BPA Call, Purchase Order, Delivery Order, or Definitive Contract), important for contract negotiation strategy
- **NAICS Code & Description** - Industry classification code showing the contract category (e.g., IT consulting, manufacturing)
- **Recipient Location** - State and city where work is performed and contractor is located, useful for geographic analysis
- **Period of Performance** - Start and end dates of the contract, showing contract duration and timeline
- **Product Service Code** - Specific commodity or service type being procured, enabling detailed market research
- **Competition Details** - Extent competed and set-aside information, revealing bidding dynamics and opportunity access

## Demo Video

Demo video coming soon.

## Input

Configure your search with these options:

**Primary Search Filters:**

- **Keyword Search** - Find contracts by description or award title (e.g., "cybersecurity", "cloud services")
- **Max Items** - Number of records to retrieve. Free users: up to 100. Paid users: up to 1,000,000

**Narrow Your Results:**

- **Award Types** - Filter by contract type: A=BPA Call, B=Purchase Order, C=Delivery Order, D=Definitive Contract
- **Date Range** - Enter start and end dates (YYYY-MM-DD format) to find contracts awarded during a specific period
- **Awarding Agency** - Search by agency name (e.g., "Department of Defense", "Department of Homeland Security")
- **NAICS Codes** - Filter by industry code(s) to find contracts in your sector
- **Award Value Range** - Set minimum and maximum contract amounts in USD
- **Recipient Name** - Find contracts awarded to a specific contractor (partial name matching supported)
- **Place of Performance State** - Filter by 2-letter state code where work is performed

**Advanced Options:**

- **Sort By** - Order results by: Award Amount, Performance Start Date, Performance End Date, or Award Date
- **Sort Order** - Choose ascending (lowest/oldest first) or descending (highest/newest first)
- **Detailed Award Information** - Enable to get additional fields like recipient address, contract classification details, and set-aside information (slower but more complete)
- **Max Concurrency** - Parallel processing for detail retrieval (default: 5, range: 1-20)
- **Request Delay** - Milliseconds between requests (default: 500ms)

**Example Input:**

```
{
  "keywords": "cybersecurity",
  "maxItems": 10,
  "awardTypes": ["A", "B", "C", "D"],
  "startDate": "2025-01-01",
  "endDate": "2025-12-31",
  "awardingAgencyName": "Department of Defense",
  "naicsCodes": ["541512", "541519"],
  "minAwardAmount": 50000,
  "maxAwardAmount": 5000000,
  "placeOfPerformanceState": "VA",
  "sortBy": "Award Amount",
  "sortOrder": "desc",
  "detailedAwardInfo": false
}
```

## Output

Each record contains comprehensive contract award information ready for analysis and integration.

**Sample Output:**

```
{
  "awardId": "CONT_AWD_GS07F1234-5678",
  "recipientName": "TechCorp Solutions Inc",
  "recipientUei": "AB1234567890",
  "recipientCity": "Arlington",
  "recipientState": "VA",
  "awardAmount": 2500000,
  "awardingAgency": "Department of Defense",
  "awardingSubAgency": "Defense Counterintelligence and Security Agency",
  "awardType": "B",
  "description": "Cloud security infrastructure services and support",
  "naicsCode": "541512",
  "naicsDescription": "Computer Systems Design Services",
  "productServiceCode": "D700",
  "periodOfPerformanceStartDate": "2025-02-01",
  "periodOfPerformanceEndDate": "2026-02-01",
  "placeOfPerformanceState": "VA",
  "placeOfPerformanceCity": "Washington",
  "extentCompeted": "Competed",
  "typeSetAside": "None",
  "url": "https://www.usaspending.gov/search/?tab=awards&id=...",
  "scrapedAt": "2025-02-24T10:30:00.000Z"
}
```

**Download Options:**

- CSV - Import into spreadsheets and databases
- Excel - Ready for analysis with formatting
- JSON - Direct integration with applications

## Why Choose the Government Contract Awards Scraper?

**Direct Access to Official Data** - Connects to USAspending.gov, the authoritative federal government source for all contract awards. Real-time data with no intermediaries or outdated information.

**Comprehensive Filtering** - Unlike generic government databases, this tool offers granular filters for agency, industry code, keyword, date range, award value, and location - giving you exactly what you need without sifting through irrelevant results.

**No Technical Skills Required** - Simple web interface. No coding, no setup complexity. Business users can get results in seconds.

**Detailed Award Information** - Optional mode to retrieve complete award details including recipient address, contract pricing classification, and set-aside information that's often missing from search results.

**Large-Scale Data Collection** - Handle millions of records with cursor-based pagination. Export everything from a quick analysis to a full competitive market analysis.

**Real-Time Government Data** - Access the latest contract awards as soon as they're published. Perfect for bid tracking and opportunity identification.

**Affordable Plans** - Free tier covers 100 records per run. Paid plans support up to 1 million records, ideal for comprehensive market research.

## How to Use

No technical skills required. Follow these simple steps:

1. **Create Your Account** - [Sign up for a free Apify account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp)
2. **Find This Actor** - Search for "Government Contract Awards Scraper" in the Apify platform
3. **Configure Your Search** - Fill in your filters:

- Enter keywords or leave blank for all results
- Select award types you're interested in
- Set date range and agency filters
- Specify NAICS codes or location if needed
- Set max items to retrieve
4. **Run the Tool** - Click Start and let it collect the data (usually takes 30 seconds to a few minutes depending on volume)
5. **Download Your Results** - Choose CSV, Excel, or JSON format and download your contract data
6. **Analyze or Integrate** - Use the data in spreadsheets, CRM systems, databases, or business intelligence tools

That's it. Within minutes you'll have official government contract award data ready for analysis.

## Business Use Cases

**Government Contractors & Suppliers** - Track new contract opportunities from your target agencies. Set up regular searches by NAICS code and agency to identify bid opportunities before competitors. Monitor contract awards to competing vendors to understand contract terms, scope, and win strategies.

**Business Analysts & Market Researchers** - Research federal spending patterns by industry, agency, and location. Analyze contract sizes and trends over time. Benchmark your company's performance against competitors with similar government contracts.

**Sales & BD Teams** - Identify companies winning government contracts in your space and target them for partnerships. Research which agencies are actively buying in your industry. Understand government buyer trends and patterns.

**Financial & Investment Professionals** - Track federal spending trends and economic indicators by agency and sector. Analyze contract awards to public companies for investment research. Identify emerging contractors and small business award trends.

**Government Compliance Teams** - Monitor your organization's contract awards and performance metrics. Track award amounts and dates for compliance reporting. Research agency spending patterns for budget planning.

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ Government Contract Awards Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the Government Contract Awards Scraper page on the Apify Store.
3. 🎯 **Set input.** Configure the input fields in the form (or paste a JSON), then set `maxItems`.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Data & Analytics     - Build trend reports and dashboards from live source data - Feed BI tools, warehouses, and ML pipelines with structured records - Run periodic snapshots to track changes over time - Compare segments, regions, or categories with consistent fields | ### 🏢 Operations & Strategy     - Monitor competitor moves, pricing, and inventory shifts - Build internal directories and lookup tools backed by current data - Power workflows that depend on fresh source records - Cut manual data-gathering time from hours to minutes |
| --- | --- |
| ### 🎯 Marketing & Growth     - Identify market opportunities and trending topics - Research target audiences and customer personas at scale - Power lead-generation pipelines with verified records - Track sentiment, reviews, or social signals over time | ### 🛠️ Engineering & Product     - Prototype features that need real-world data without owning a crawler - Replace fragile in-house scrapers with a managed Actor - Wire datasets into your apps via the Apify API or webhooks - Skip the proxy, retry, and parsing maintenance entirely |

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## FAQ

**How does it work?**
The tool connects to USAspending.gov, the official U.S. General Services Administration database of federal contract awards. It searches using your filters and returns matching contracts with detailed information. An optional enrichment mode retrieves additional fields for complete records. The tool uses the public government data source.

**What's the difference between free and paid?**
Free users can retrieve up to 100 records per run. Paid users can get up to 1,000,000 records per run, enabling comprehensive market analysis and bulk exports. Both have unlimited runs.

**How accurate is the data?**
100% accurate - the data comes directly from USAspending.gov, the official government source. All federal contracts over a certain threshold are required to be published here.

**Can I schedule regular runs?**
Yes. Use the Apify scheduler to run searches daily, weekly, or monthly. Combine with webhooks or email notifications to get alerts when new contracts matching your criteria are awarded.

**What if I need contracts from a specific date range?**
Use the Start Date and End Date filters. Enter dates in YYYY-MM-DD format. The tool searches contracts based on their action date (date signed or awarded).

**Can I export to Excel or integrate with my CRM?**
Yes. Export directly to CSV, Excel, or JSON. Use integrations with Zapier or Make to automatically push data into your CRM, spreadsheet, or database.

**What if no results come back?**
Your filters may be too restrictive. Try removing some filters or expanding date ranges. Use the Keyword Search alone to see all contracts, then add filters incrementally.

**How fresh is the data?**
USAspending.gov is updated regularly with newly published federal contracts. Most new awards appear within days of being awarded.

**What does the "Detailed Award Information" option do?**
When enabled, the tool retrieves the complete award record for each contract, including recipient address, contract classification details, and set-aside information. Takes longer but provides more complete data. Recommended for small to medium result sets.

## Integrate Government Contract Awards Scraper with any app

Connect this tool with your existing applications and workflows:

- [Make](https://docs.apify.com/platform/integrations/make) - Automate workflows and connect with 1000s of apps
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Connect with 5000+ business applications
- [GitHub](https://docs.apify.com/platform/integrations/github) - Version control and automation
- [Slack](https://docs.apify.com/platform/integrations/slack) - Get instant notifications when new contracts are found
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Build automated data pipelines
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export results directly to cloud storage

Set up webhooks to automatically trigger actions when new contracts matching your criteria are awarded. Perfect for automated bid tracking, CRM updates, and real-time alerts.

## More ParseForge Actors

Extend your government and business research with these related tools:

- [GSA eLibrary Scraper](https://apify.com/parseforge/gsa-elibrary-scraper) - Extract GSA schedule contracts and rates
- [FINRA BrokerCheck Scraper](https://apify.com/parseforge/finra-brokercheck-scraper) - Research financial professionals and firms
- [Franchise Direct Scraper](https://apify.com/parseforge/franchisedirect-scraper) - Find franchise opportunities and business investments

Browse our [complete collection of data extraction tools](https://apify.com/parseforge) for more.

## Need Help?

**Check the FAQ above** - Most questions about filters, output formats, and scheduling are answered there.

**Review the Input Guide** - The Input section explains each filter and how to use it effectively.

**Contact ParseForge Support** - Visit our support page or contact us directly for assistance with custom configurations or troubleshooting.

## Contact

Have a question? Need a different government data source? Want to request a custom scraper?

Contact us at [https://tally.so/r/BzdKgA](https://tally.so/r/BzdKgA)

## Disclaimer

This tool is an independent application and is not affiliated with, endorsed by, or sponsored by the U.S. General Services Administration, the Department of Defense, or any other federal agency. USAspending.gov is a public government resource, and this tool accesses publicly available data. All trademarks mentioned are the property of their respective owners.

---

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Government%20Contract%20Awards%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Government%20Contract%20Awards%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Government%20Contract%20Awards%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Government%20Contract%20Awards%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

---

## 🔌 Integrate with any app

Government Contract Awards Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 🔗 Recommended Actors

- [**🔍 Google Search Scraper**](https://apify.com/parseforge/google-search-scraper) - Multi-engine SERP results with country and language targeting
- [**🗺️ Nominatim OSM Scraper**](https://apify.com/parseforge/nominatim-osm-scraper) - Geocode addresses via OpenStreetMap
- [**📊 Indexmundi Scraper**](https://apify.com/parseforge/indexmundi-scraper) - Global demographic and economic indicators
- [**📰 RAG Web Browser**](https://apify.com/parseforge/rag-web-browser) - Crawl and extract clean text from any URL for AI retrieval
- [**🌐 Website Content Crawler**](https://apify.com/parseforge/website-content-crawler) - Crawl entire sites and export structured content

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more reference-data scrapers.