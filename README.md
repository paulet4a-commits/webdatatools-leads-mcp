# WebDataTools Leads, jobs & company data MCP server
`webdatatools-leads-mcp`

An MCP server with 49 leads, jobs & company data tools for AI agents — Claude Desktop, Cursor, Cline or any MCP client. Company profiles from a domain, hiring signals from ATS boards, Y Combinator companies, Wikidata enrichment, e-mail validation, OpenStreetMap places, market quotes and remote jobs.

**This server uses *your own* Apify API token.** Every tool call runs a [WebDataTools](https://apify.com/webdatatools) Actor under your Apify account and is billed to your Apify credit — pay per result, the price is in each tool description. Your token is only sent to Apify's API.

## Quick start

Requires Node.js 18+.

```bash
APIFY_TOKEN=apify_api_... npx -y github:paulet4a-commits/webdatatools-leads-mcp
```

Get a free token (the free plan includes monthly credit): https://console.apify.com/settings/integrations

## Claude Desktop / Cursor

Add this to `claude_desktop_config.json` (Claude Desktop) or `.cursor/mcp.json` (Cursor):

```json
{
  "mcpServers": {
    "webdatatools-leads": {
      "command": "npx",
      "args": [
        "-y",
        "github:paulet4a-commits/webdatatools-leads-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "apify_api_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```

## Tools (49)

| Tool | What it does | Price (free plan) | Backing Actor |
|---|---|---|---|
| `career_site_jobs_api` | Career Site Jobs API (Greenhouse, Lever, Ashby, Workday +1) | $0.0013 / job | [Actor](https://apify.com/webdatatools/career-site-jobs-api) |
| `workday_jobs_scraper` | Workday Jobs Scraper | $0.00005 / job | [Actor](https://apify.com/webdatatools/workday-jobs-scraper) |
| `google_maps_scraper` | Google Maps Scraper | $0.000097 / place | [Actor](https://apify.com/webdatatools/google-maps-scraper) |
| `2gis_places_scraper` | 2GIS Places Scraper (Phones, Websites, Ratings, Hours) | $0.00024 / place | [Actor](https://apify.com/webdatatools/2gis-places-scraper) |
| `linkedin_jobs_scraper` | LinkedIn Jobs Scraper | $0.00025 / job | [Actor](https://apify.com/webdatatools/linkedin-jobs-scraper) |
| `company_360` | Company 360: full company profile from a domain | $0.02 / company | [Actor](https://apify.com/webdatatools/company-360) |
| `hiring_signals` | Hiring Signals Scraper (Greenhouse, Lever, Ashby, Workable) | $0.002 / result | [Actor](https://apify.com/webdatatools/hiring-signals) |
| `yc_companies_scraper` | Y Combinator Companies & Founders Scraper | $0.00081 / result | [Actor](https://apify.com/webdatatools/yc-companies-scraper) |
| `wikidata_entity_enrichment` | Wikidata Entity & Company Enrichment (facts, IDs, links) | $0.0004 / result | [Actor](https://apify.com/webdatatools/wikidata-entity-enrichment) |
| `email_validator` | Email Validator & Verifier — Bulk Email Check | $0.0005 / email | [Actor](https://apify.com/webdatatools/email-validator) |
| `overpass_poi_extractor` | OpenStreetMap POI Extractor (Overpass API: shops, amenities) | $0.00035 / place | [Actor](https://apify.com/webdatatools/overpass-poi-extractor) |
| `market_quotes` | Stock, Crypto & FX Quotes | $0.00044 / Quote | [Actor](https://apify.com/webdatatools/market-quotes) |
| `yahoo_finance_scraper` | Yahoo Finance Scraper (Quotes, Fundamentals, Financials, News) | $0.0006 / symbol | [Actor](https://apify.com/webdatatools/yahoo-finance-scraper) |
| `dexscreener_scraper` | DexScreener Scraper (DEX Pairs, Prices, Liquidity, Boosts) | $0.00024 / row | [Actor](https://apify.com/webdatatools/dexscreener-scraper) |
| `polymarket_scraper` | Polymarket Scraper (Prediction Markets, Odds, Volume) | $0.00046 / market | [Actor](https://apify.com/webdatatools/polymarket-scraper) |
| `stocktwits_scraper` | StockTwits Scraper (Messages, Sentiment, Trending) | $0.00014 / message | [Actor](https://apify.com/webdatatools/stocktwits-scraper) |
| `economic_calendar_scraper` | Economic Calendar Scraper (Forex Events, Impact, Forecasts) | $0.0005 / event | [Actor](https://apify.com/webdatatools/economic-calendar-scraper) |
| `crypto_fear_greed_index` | Crypto Fear & Greed Index (Daily History, Bitcoin Sentiment) | $0.00035 / day | [Actor](https://apify.com/webdatatools/crypto-fear-greed-index) |
| `remote_jobs_aggregator` | Remote Jobs Aggregator (RemoteOK, WWR, Hacker News) | $0.001 / Job | [Actor](https://apify.com/webdatatools/remote-jobs-aggregator) |
| `greenhouse_jobs_scraper` | Greenhouse Jobs Scraper | $0.001 / job | [Actor](https://apify.com/webdatatools/greenhouse-jobs-scraper) |
| `lever_jobs_scraper` | Lever Jobs Scraper | $0.001 / job | [Actor](https://apify.com/webdatatools/lever-jobs-scraper) |
| `ashby_jobs_scraper` | Ashby Jobs Scraper | $0.001 / job | [Actor](https://apify.com/webdatatools/ashby-jobs-scraper) |
| `smartrecruiters_jobs_scraper` | SmartRecruiters Jobs Scraper | $0.001 / job | [Actor](https://apify.com/webdatatools/smartrecruiters-jobs-scraper) |
| `seek_jobs_scraper` | Seek Jobs Scraper (Australia & New Zealand) | $0.001 / job | [Actor](https://apify.com/webdatatools/seek-jobs-scraper) |
| `dice_jobs_scraper` | Dice Jobs Scraper | $0.001 / job | [Actor](https://apify.com/webdatatools/dice-jobs-scraper) |
| `autoscout24_scraper` | AutoScout24 Scraper | $0.00042 / listing | [Actor](https://apify.com/webdatatools/autoscout24-scraper) |
| `rightmove_scraper` | Rightmove Scraper | $0.001 / property | [Actor](https://apify.com/webdatatools/rightmove-scraper) |
| `wellfound_jobs_scraper` | Wellfound Jobs Scraper (AngelList Startup Jobs) | $0.00149 / job | [Actor](https://apify.com/webdatatools/wellfound-jobs-scraper) |
| `yandex_maps_scraper` | Yandex Maps Scraper (Places, Ratings, Phones) | $0.00019 / place | [Actor](https://apify.com/webdatatools/yandex-maps-scraper) |
| `craigslist_scraper` | Craigslist Scraper (Listings, Prices, Locations) | $0.001 / listing | [Actor](https://apify.com/webdatatools/craigslist-scraper) |
| `jobstreet_scraper` | JobStreet Scraper (Malaysia, Singapore, PH, ID + JobsDB) | $0.001 / job | [Actor](https://apify.com/webdatatools/jobstreet-scraper) |
| `infojobs_scraper` | InfoJobs Scraper (Spain Jobs, Salaries, Companies) | $0.001 / job | [Actor](https://apify.com/webdatatools/infojobs-scraper) |
| `stepstone_scraper` | StepStone Scraper (Germany, Austria, Belgium Jobs) | $0.0004 / job | [Actor](https://apify.com/webdatatools/stepstone-scraper) |
| `naukri_jobs_scraper` | Naukri Jobs Scraper (Salary, Skills, Company Rating) | $0.00036 / job | [Actor](https://apify.com/webdatatools/naukri-jobs-scraper) |
| `zillow_scraper` | Zillow Scraper (Homes for Sale, Rent & Sold, Zestimates) | $0.00044 / home | [Actor](https://apify.com/webdatatools/zillow-scraper) |
| `zillow_detail_scraper` | Zillow Home Details Scraper (Description, Photos, History) | $0.003 / home | [Actor](https://apify.com/webdatatools/zillow-detail-scraper) |
| `redfin_scraper` | Redfin Scraper (Homes for Sale, Prices, Details) | $0.0004 / home | [Actor](https://apify.com/webdatatools/redfin-scraper) |
| `kleinanzeigen_scraper` | Kleinanzeigen Scraper (Ads, Prices, Locations) | $0.001 / ad | [Actor](https://apify.com/webdatatools/kleinanzeigen-scraper) |
| `google_maps_email_extractor` | Google Maps Email Extractor: Only Places With E-mail | $0.0008 / Place | [Actor](https://apify.com/webdatatools/google-maps-email-extractor) |
| `yellowpages_scraper` | YellowPages Business Scraper (USA Listings) | $0.0007 / business | [Actor](https://apify.com/webdatatools/yellowpages-scraper) |
| `arbeitsagentur_jobs_scraper` | Arbeitsagentur Jobs Scraper (Germany Job Listings) | $0.00081 / job | [Actor](https://apify.com/webdatatools/arbeitsagentur-jobs-scraper) |
| `himalayas_jobs_scraper` | Himalayas Jobs Scraper (Remote Jobs with Filters) | $0.0008 / job | [Actor](https://apify.com/webdatatools/himalayas-jobs-scraper) |
| `reed_jobs_scraper` | Reed Jobs Scraper (UK Jobs, Salaries, Locations) | $0.0004 / job | [Actor](https://apify.com/webdatatools/reed-jobs-scraper) |
| `google_jobs_scraper` | Google Jobs Scraper (Job Listings, Companies, Sources) | $0.004 / job | [Actor](https://apify.com/webdatatools/google-jobs-scraper) |
| `foundit_jobs_scraper` | Foundit Jobs Scraper (India Jobs, Salaries, Skills) | $0.00141 / job | [Actor](https://apify.com/webdatatools/foundit-jobs-scraper) |
| `totaljobs_scraper` | Totaljobs Scraper (UK Jobs, Salaries, Locations) | $0.0012 / job | [Actor](https://apify.com/webdatatools/totaljobs-scraper) |
| `linkedin_company_scraper` | LinkedIn Company Scraper (Public Company Pages) | $0.0035 / company | [Actor](https://apify.com/webdatatools/linkedin-company-scraper) |
| `naukrigulf_jobs_scraper` | NaukriGulf Jobs Scraper (Gulf Job Listings) | $0.00044 / job | [Actor](https://apify.com/webdatatools/naukrigulf-jobs-scraper) |
| `propertyfinder_scraper` | Property Finder Scraper (UAE Rent & Sale Listings) | $0.00081 / listing | [Actor](https://apify.com/webdatatools/propertyfinder-scraper) |

## More WebDataTools MCP servers

- [webdatatools-mcp-server](https://github.com/paulet4a-commits/webdatatools-mcp-server) — the 10 most popular tools in one server
- [webdatatools-domain-mcp](https://github.com/paulet4a-commits/webdatatools-domain-mcp) — Domain & website intelligence
- [webdatatools-rag-mcp](https://github.com/paulet4a-commits/webdatatools-rag-mcp) — Web content for AI & RAG
- [webdatatools-social-mcp](https://github.com/paulet4a-commits/webdatatools-social-mcp) — Search, video & social data
- [webdatatools-dev-mcp](https://github.com/paulet4a-commits/webdatatools-dev-mcp) — Developer, app & research data

## License

MIT
