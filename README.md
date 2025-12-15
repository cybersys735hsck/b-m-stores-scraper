# B&M Stores Scraper

B&M Stores Scraper is a data extraction tool designed to collect structured product and store-related information from bmstores.co.uk. It helps teams turn publicly available retail listings into clean, usable data for analysis, monitoring, and decision-making.

Built for reliability and clarity, this project focuses on delivering consistent product data from a major UK retailer in a format that’s easy to integrate into analytics workflows.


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
  If you are looking for <strong>b-m-stores-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts product and catalog data from B&M Stores’ online presence.
It solves the problem of manually tracking fast-changing retail products and pricing.
It’s ideal for analysts, developers, and e-commerce teams who need structured retail data.

### Retail Data Collection Context

- Targets large-scale UK variety retail listings
- Handles frequently updated product catalogs
- Normalizes pricing and availability information
- Outputs data ready for analytics or reporting
- Designed for repeatable, automated runs

## Features

| Feature | Description |
|----------|-------------|
| Product Listing Extraction | Collects product names, categories, and URLs from listings. |
| Price Monitoring | Captures current pricing to support comparison and trend analysis. |
| Category Mapping | Organizes products into clear retail categories. |
| Structured Output | Delivers clean, machine-readable data formats. |
| Scalable Runs | Handles large product catalogs efficiently. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| product_name | The displayed name of the product. |
| product_url | Direct link to the product page. |
| price | Current listed price of the product. |
| category | Retail category or department. |
| availability | Stock or availability indicator if present. |
| image_url | Main product image URL. |

---

## Example Output

    [
      {
        "product_name": "Garden Storage Box",
        "product_url": "https://www.bmstores.co.uk/products/garden-storage-box",
        "price": "£39.99",
        "category": "Garden & Outdoor",
        "availability": "In stock",
        "image_url": "https://www.bmstores.co.uk/images/storage-box.jpg"
      }
    ]

---

## Directory Structure Tree

    B&M Stores Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── collectors/
    │   │   ├── product_collector.py
    │   │   └── category_parser.py
    │   ├── processors/
    │   │   └── data_normalizer.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **E-commerce analysts** use it to track B&M product prices, so they can identify pricing trends.
- **Market researchers** use it to analyze category distributions, so they can understand retail focus areas.
- **Data teams** use it to build retail datasets, so they can feed dashboards and reports.
- **Developers** use it to integrate retail data into internal tools, so they can automate insights.

---

## FAQs

**Does this scraper track all B&M products?**
It targets publicly available online listings and categories. Coverage depends on what is visible on the site at runtime.

**Can the output be used in spreadsheets or databases?**
Yes, the structured output is suitable for spreadsheets, databases, and analytics pipelines.

**How often can it be run?**
It’s designed for repeatable runs and can be scheduled as frequently as needed based on data update requirements.

**Does it handle catalog changes?**
The scraper is built to adapt to common listing changes, but major site redesigns may require updates.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes several hundred product listings per minute under standard conditions.

**Reliability Metric:** Maintains a high success rate across repeated runs with consistent data structure.

**Efficiency Metric:** Optimized requests minimize unnecessary page loads and reduce runtime.

**Quality Metric:** High data completeness with accurate product names, prices, and categories across listings.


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
