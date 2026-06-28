[Idnesreality Propertydetails Spider](https://apify.com/getdataforme/idnesreality-propertydetails-spider?fpr=data)

## Description

Extract detailed property data from idnes.cz, including pricing, location, features, broker contacts, and images. Perfect for real estate pros and analysts doing market research. Supports multi-URL scraping, structured JSON output, geolocation, and requires no coding. Reliable and fast.

---

# Idnesreality Propertydetails Spider

The Idnesreality Propertydetails Spider is a powerful Apify Actor designed to scrape detailed property information from idnes.cz, a leading Czech real estate platform. It extracts comprehensive data such as pricing, location, property features, broker contacts, and images, enabling users to gather accurate and structured real estate insights quickly. This tool is ideal for real estate professionals, analysts, and businesses needing reliable data for market research and decision-making.

## Features

- **Comprehensive Data Extraction**: Scrapes key property details including title, price, location, area measurements, condition, energy class, and broker information.
- **Multi-URL Support**: Processes multiple property URLs in a single run, allowing batch scraping for efficiency.
- **Structured JSON Output**: Delivers clean, machine-readable data with consistent formatting for easy integration into databases or analysis tools.
- **Image and Facility Details**: Captures property images, facilities (e.g., cellar, gas, water), and additional features for a complete profile.
- **Geolocation Data**: Includes latitude and longitude coordinates for mapping and location-based analysis.
- **Reliable and Fast**: Built with robust error handling to ensure high success rates and quick processing times.
- **No Coding Required**: User-friendly interface for configuring inputs and running extractions directly on Apify.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | A list of URLs pointing to specific property detail pages on idnes.cz. Each URL must be a valid HTTP/HTTPS link. At least one URL is required. | ["[https://reality.idnes.cz/detail/prodej/dum/radkov/69bc059a4eb2eab6bb0b9a66/](https://reality.idnes.cz/detail/prodej/dum/radkov/69bc059a4eb2eab6bb0b9a66/)"] |

## Example Usage

To run the Actor, provide the input in JSON format. Here's an example:

```
{
  "Urls": [
    "https://reality.idnes.cz/detail/prodej/dum/radkov/69bc059a4eb2eab6bb0b9a66/"
  ]
}
```

The Actor will output structured data like this:

```
[
  {
    "Listing Title": "Prodej domu 90 m² s pozemkem 443 m²",
    "Price": "1350000",
    "Price Note": null,
    "Location": "Radkov, okres Opava",
    "House Type": "Prodej, rodinný dům, 118 m², Radkov, okres Opava",
    "Land Area": "443 m",
    "Built-up Area": "64 m",
    "Usable Area": "90 m",
    "Property ID": "IDNES-655056",
    "Condition": "před rekonstrukcí",
    "Building Material": "cihlová",
    "Energy Class": "G (vyhl. č. 264/2020 Sb.)",
    "Broker Contact": {
      "Broker Name": "Ing. Jarmila Špirutová",
      "Phone": "+420 739 123 332",
      "Email": "spirutova@dumrealit.cz",
      "Agency": "Dumrealit.cz",
      "Agency Address": ""
    },
    "Detailed Description": "Nabízíme k prodeji samostatně stojící rodinný dům se zastavěnou plochou 118m a užitnou plochou 90m v obci Radkov, okres Opava. Nemovitost se nachází v klidné lokalitě s venkovským charakterem, která nabízí dostatek soukromí i příjemné prostředí pro bydlení či rekreaci. Dům stojí na pozemku o celkové výměře 443 m. Objekt je přízemní s půdním prostorem a sklepem. Nemovitost je určená k celkové rekonstrukci, což novému majiteli poskytuje ideální příležitost přizpůsobit si dispozici i standard bydlení dle vlastních představ. Stavba je napojen na inženýrské sítě – k dispozici je plyn a obecní vodovod, odpad je řešen formou žumpy. Rodinný dům působí původním dojmem a nabízí základ pro kompletní modernizaci, případně i rozšíření. Okolí domu tvoří pozemek, který lze využít pro zahradu, odpočinkovou zónu či další úpravy dle individuálních potřeb. Obec Radkov se nachází v dostupné vzdálenosti od Opavy a nabízí klidné bydlení v přírodě s dobrou dostupností do města. Lokalita je ideální pro ty, kteří hledají únik od ruchu města a zároveň chtějí mít základní občanskou vybavenost v dosahu. Tato nemovitost představuje zajímavou investiční příležitost nebo ideální projekt pro vlastní bydlení podle vlastních představ. Zaujala vás tato nabídka s potenciálem? Neváhejte mě kontaktovat pro více informací nebo domluvení prohlídky. Ev. číslo: 655056.",
    "Images": [
      "https://sta-reality2.1gr.cz/sta/compile/thumbs/c/4/d/b67b3a9db840f9bf382401c08e488.jpg?gt=r",
      "https://sta-reality2.1gr.cz/sta/compile/thumbs/b/3/2/0f9c5979e582611deddd334e56dd1.jpg?gt=r",
      "https://sta-reality2.1gr.cz/sta/compile/thumbs/1/6/1/804372dd05de6ad535f908d8768d9.jpg?gt=r",
      "https://sta-reality2.1gr.cz/sta/compile/thumbs/1/b/6/6f42c70aeb20de10ff531439ce8fb.jpg?gt=r"
    ],
    "Facilities": {
      "cellar": true,
      "gas": true,
      "water": true,
      "sewage": true
    },
    "Additional Features": [
      "Cellar"
    ],
    "Listing URL": "https://reality.idnes.cz/detail/prodej/dum/radkov/69bc059a4eb2eab6bb0b9a66/",
    "Meta Title": "Prodej, rodinný dům, 118 m2, Radkov, okres Opava | Reality.iDNES.cz",
    "Meta Description": "Prodej domu 90 m² s pozemkem 443 m², Radkov, okres Opava. Cena 1 350 000 Kč. Nabízí realitní kancelář Dumrealit.cz. Nabízíme k prodeji samostatně stojící rodinný dům se zastavěnou plochou 118m a užitnou plochou 90m v obci Radkov, okres Opava. Nemovitost se nachází v klidné lokalitě s venkovským…",
    "Status": "Available",
    "Coordinates": {
      "lat": "49.8291185",
      "lon": "17.7702049"
    },
    "actor_id": "cMTUwNtNdNFmDd7Pc",
    "run_id": "1PfeZ5oGbXt3MF4jE"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on property prices, locations, and features to analyze real estate trends in the Czech market.
- **Competitive Intelligence**: Monitor competitor listings and pricing strategies for real estate agencies.
- **Price Monitoring**: Track price changes and availability for specific properties to inform investment decisions.
- **Content Aggregation**: Collect detailed property descriptions and images for creating real estate databases or websites.
- **Academic Research**: Study housing markets, urban development, or socio-economic factors using structured property data.
- **Business Automation**: Automate data collection for CRM systems, lead generation, or reporting in real estate businesses.

## Installation and Usage

1. Search for "Idnesreality Propertydetails Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs data in JSON format as an array of objects, each representing a scraped property. Key fields include basic details like "Listing Title", "Price", and "Location"; structural info such as "Land Area", "Usable Area", and "Condition"; contact info via "Broker Contact"; descriptive content in "Detailed Description"; media links in "Images"; utility details in "Facilities"; and metadata like "Listing URL", "Coordinates", and run identifiers. This structured output ensures easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!