[Housesigma](https://apify.com/lexis-solutions/housesigma?fpr=data)

![banner](https://images.apifyusercontent.com/jxzhxEdH8gbHezEbYG6bM4KLsDc2Pg2UJQpVcGaPy8I/w:1800/cb:1/aHR0cHM6Ly9sZXhpcy1zb2x1dGlvbnMtYXBpZnkuZnJhMS5jZG4uZGlnaXRhbG9jZWFuc3BhY2VzLmNvbS9iYW5uZXJzL2hvdXNlLXNpZ21hLnBuZw.webp)

👋 Welcome to the Housesigma.com Scraper, an actor designed to help you gather real estate listings from HouseSigma.com! With this actor, you can easily search for property listings based on location, property type, price range.

## Introduction

The housesigma.com Scraper is a web scraping tool designed to extract real estate listing data from housesigma.com This actor helps buyers, investors, and analysts collect detailed property information such as listing status, pricing, location, and community data.

## Use Cases

Here are some typical scenarios in which the housesigma.com Scraper can be useful:

- **Home buyers** can use the scraper to monitor available properties in specific areas and price ranges.
- **Real estate investors** can track market trends, analyze sold history, and make informed decisions.
- **Data analysts** can extract historical and real-time property data for analysis housing market.
- **Developers** can use the scraper to integrate real estate data into dashboards, CRMs, or custom applications.

---

## ⚠️ Important: Extracting Data from Watched Areas Requires Authentication

Access to watched areas (polygons) is restricted to authenticated users. Each area is identified by a `polygonId`, which is essential for the scraping process. Therefore, user cookies are required.

> Here is how you can integrate your cookies:
> 
> 
> 
> 
> 1. Install the [**Cookie-Editor** Chrome extension](https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm?pli=1).
> 2. Go to [House Sigma Website](https://housesigma.com/).
> 3. Login to your account
> 4. Open the **Cookie-Editor** extension and **export your cookies** in **JSON format**.
> 5. Copy the exported cookie data and **paste it into the input field `cookies`**.
> ![Example 1](https://images.apifyusercontent.com/fdIxoUAB1IYnNKoAuSzU5B3HQgqpzxgmpWyi4br7LOc/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9xTEJGM21Cay9jb29raWVzLTEucG5n.webp) ![Example 2](https://images.apifyusercontent.com/w2rsP9xPyqubac0nDC7vFbpZmqtXu1Q0AiTWFNypc94/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby81eHJ6WEw5Ui9jb29raWVzLTIucG5n.webp) ![Example 3](https://images.apifyusercontent.com/q5ifGwXhQjy3FqAcuSxvCTynOiiNFWKhG7ZtJtzlJjA/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9MZDVGQ05TTS9jb29raWVzLTMucG5n.webp)
> 6. Make sure that the cookies have this schema defined:

```
[
    {
        "domain": "housesigma.com",
        "hostOnly": true,
        "httpOnly": false,
        "name": "storeAsyc_desk",
        "path": "/",
        "sameSite": null,
        "secure": false,
        "session": true,
        "storeId": null,
        "value": "YOUR_VALUE" // IMPORTANT: MAKE SURE THAT THIS FIELD IS INCLUDED
    },
    ...The rest of your cookie objects,
]
```

> if `storeAsync_desk` doesn't exist in your cookie or doesn't have a value, then extraction from the local storage is necessary

> step 1: open browser dev tools from the site

> step 2: click on `Application` > ![Example 3](https://images.apifyusercontent.com/GUYLnGk6qmUUEjMK277qiSmqw0iwwHJwFI3WmN4GP4g/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9acFhMRFFGSi9zdGVwLTIucG5n.webp)

> step 3: open local storage tab and click on `https://housesigma.com/`, you will see the stored values related to your current sessions
> ![Example 3](https://images.apifyusercontent.com/LOV7aA42DPj0IkLVftRowFy9NQhPU1ntWwlbZmmOylI/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby94cVdKaFNGOS9zdGVwLTMucG5n.webp)

> step 4: copy the value from the `access_token` key and add it in the `token` field in the actor input schema
> ![Example 3](https://images.apifyusercontent.com/he8aRYXPMg_0jOGdZD7jGMtviP5GHmKwf-tNr9MH38o/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9NRDNESjYwQy9zdGVwLTQucG5n.webp)

> 1. Go to [Watched Area Inventory](https://housesigma.com/user/watched/areas-summary)
> 2. Create a new watched area or select an existing one.
> 3. Copy either the polygon ID or the watched area URL, and paste it into the appropriate field in the input schema.

---

## Input 📥

To use this actor, you need to provide the following input:

- Field: **startUrls**

- Type: array
- Required: No
- Description: URLs to start with.
- Example: `[{"url": "https://www.housesigma.com/property-for-sale/"}]`
- Field: **maxItems**

- Type: integer
- Required: Yes
- Description: Limit the number of items to be scraped (0 for unlimited)
- Default: 10
- Field: **proxyConfiguration**

- Type: object
- Required: No
- Description: Your proxy configuration from Apify
- Default: `{"useApifyProxy": true, "apifyProxyGroups": []}`
- Field: **query**

- Type: string
- Required: No
- Description: Search query
- Field: **listType**

- Type: array
- Required: No
- Description: Type of property
- Options: "1" => "For Sale", "2" => "For Rent"
- Field: **houseType**

- Type: array
- Required: No
- Description: Type of property
- Options Example: "D." => "Detached", "S." => "Semi-Detached"
- Field: **priceMin**

- Type: integer
- Required: No
- Description: Minimum price
- Field: **priceMax**

- Type: integer
- Required: No
- Description: Maximum price
- Field: **listingDays**

- Type: array
- Required: No
- Description: Number of days
- Options Example: "-15" => "More than 15 days ago", "-30" => "More than 30 days ago", "-60" => "More than 60 days ago", "-90" => "More than 90 days ago"
- Field: **polygonId**

- Type: string
- Required: No
- Description: Add your watched area polygon id found from here `https://housesigma.com/user/watched/areas-summary`
- Field: **mapZoom**

- Type: integer
- Required: No
- Description: Map zoom value
- Field: **token**

- Type: string
- Required: No
- Description: Add your token here for extracting data that requires auth (watched areas)
- Field: **cookies**

- Type: array
- Required: No
- Description: Add cookies for extracting data that requires auth (watched areas)

Note: You must provide either `query` or `listType`, `houseType`, `priceMin`, `priceMax`, `listingDays`, `polygonId` parameters or `startUrls`. The `maxItems` parameter is required.

## Output 📤

An example output looks like this:

```
{
  "url": "https://housesigma.com/on/windsor-real-estate/1183-felix-avenue/home/L4KAX7N9J1zyeRPJ/",
  "picture": "https://housesigma.com/bkv2/img/image_coming_soon_100.png",
  "houseType": "House, Detached, Single Family, Freehold",
  "address": "1183 Felix AVENUE, Windsor, ",
  "status": "For Lease",
  "dateAdded": "2025-06-09",
  "community": "Sandwich",
  "municipality": "Windsor",
  "municipalityArea": null,
  "country": "CA",
  "province": "Ontario",
  "crossStreet": "",
  "bedroom": 3,
  "bedroomPlus": 0,
  "washroom": 1,
  "garage": null,
  "price": 2300,
  "brokerage": "JUMP REALTY INC.",
  "tax": "$- / -",
  "propertyType": "House, Detached, Single Family, Freehold, Detached",
  "buildingAge": "-",
  "houseArea": "- feet²",
  "lotSize": "null x null",
  "parking": "-",
  "basement": "",
  "listing": "25014527",
  "dataSource": "realtor.ca",
  "daysOnSite": "0 days"
}
```

## How many job listings can the Housesigma Scraper extract?

The Housesigma Scraper uses pagination to extract all job listings from Housesigma. You can control the number of job listings to scrape by setting the `maxItems` input parameter. If you don't set the `maxItems` parameter, the scraper will extract all job listings available on the website.

## Why use the Jobup.ch Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape job posts in a programmatic way.
- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input the query you want to scrape and the scraper will do the rest.
- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## Need to scrape other real estate platforms?

Here are some other real estate platform scrapers you might find useful:

- United States 🇺🇸

- [Redfin Scraper](https://apify.com/lexis-solutions/redfin-scraper) - Extract property listings from Redfin, one of America's leading real estate platforms
- United Kingdom 🇬🇧

- [OnTheMarket Scraper](https://apify.com/lexis-solutions/onthemarket-com-scraper) - Collect property listings from OnTheMarket.com, a major UK property portal
- France 🇫🇷

- [SeLoger Scraper](https://apify.com/lexis-solutions/seloger-scraper) - Extract detailed property listings from SeLoger, France's leading real estate platform
- Nordic Countries

- [Hemnet.se Scraper](https://apify.com/lexis-solutions/hemnet-se-scraper) - Sweden's largest property marketplace
- [Boligsiden.dk Scraper](https://apify.com/lexis-solutions/boligsiden-dk-scraper) - Denmark's leading real estate portal
- Switzerland 🇨🇭

- [FlatFox.ch Scraper](https://apify.com/lexis-solutions/flatfox-ch-properties-scraper) - Extract property listings from FlatFox.ch, Switzerland's property platform
- Netherlands 🇳🇱

- [Pararius Scraper](https://apify.com/lexis-solutions/pararius) - Collect property listings from Pararius.com for the Dutch real estate market
- [Kamernet Scraper](https://apify.com/lexis-solutions/kamernet-scraper) - Extract rental listings from Kamernet.nl, Netherlands' largest rental platform

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: [https://www.housesigma.com](https://www.housesigma.com)