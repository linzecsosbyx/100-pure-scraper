# 100% PURE Scraper
> The 100% PURE Scraper extracts structured product and pricing data from the 100percentpure.com cosmetics store. It helps teams track products, monitor prices, and analyze make-up catalogs with clean, reusable data for analytics and decision-making.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>100-pure-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a focused data extraction solution for the 100% PURE online store, enabling reliable access to cosmetics product information.
It solves the challenge of manually collecting and maintaining up-to-date product and pricing data.
It is designed for e-commerce analysts, marketers, researchers, and developers working with cosmetics and retail data.

### E-commerce Product Intelligence
- Collects structured make-up and cosmetics product data
- Enables consistent price and catalog monitoring
- Supports data-driven market and competitor analysis
- Outputs data ready for reports, dashboards, or integrations

## Features
| Feature | Description |
|----------|-------------|
| Product catalog scraping | Extracts detailed product listings from the store. |
| Price monitoring | Captures current pricing data for analysis and tracking. |
| Structured output | Delivers clean, structured data for easy reuse. |
| Scalable crawling | Handles multiple product pages efficiently. |
| Data portability | Supports downstream use in analytics tools and spreadsheets. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_name | Name of the cosmetic or make-up product. |
| product_url | Direct URL to the product detail page. |
| price | Current listed product price. |
| currency | Currency associated with the price. |
| category | Product category or collection. |
| description | Text description of the product. |
| images | Product image URLs. |
| availability | Stock or availability status. |

---
## Example Output

    [
          {
            "product_name": "Fruit Pigmented® Lipstick",
            "product_url": "https://www.100percentpure.com/products/fruit-pigmented-lipstick",
            "price": 28.00,
            "currency": "USD",
            "category": "Makeup",
            "description": "Highly pigmented lipstick made from fruit pigments.",
            "images": [
              "https://cdn.100percentpure.com/images/lipstick-1.jpg"
            ],
            "availability": "In stock"
          }
        ]

---
## Directory Structure Tree

    100% PURE Scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler.py
    │   ├── parsers/
    │   │   └── product_parser.py
    │   ├── utils/
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.json
    ├── data/
    │   ├── sample_output.json
    │   └── inputs.example.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track product prices, so they can identify pricing trends.
- **Marketing teams** use it to analyze product catalogs, so they can optimize campaigns.
- **Retail researchers** use it to study cosmetics assortments, so they can spot market gaps.
- **Developers** use it to feed product data into dashboards, so they can automate reporting.

---
## FAQs
**Does this scraper support full product catalogs?**
Yes, it is designed to extract data across multiple product listings and categories.

**Can the data be reused in analytics tools?**
The output is structured and suitable for spreadsheets, databases, and BI platforms.

**Is this suitable for ongoing price monitoring?**
Yes, repeated runs allow you to observe price changes over time.

**What type of products are supported?**
It focuses on make-up and cosmetics available on the 100% PURE store.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes dozens of product pages per minute under normal conditions.

**Reliability Metric:** Maintains a high success rate with consistent data extraction across runs.

**Efficiency Metric:** Optimized crawling minimizes unnecessary requests and resource usage.

**Quality Metric:** Delivers high data completeness with accurate product and pricing fields.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
