[Cardmarket Card Page Details Scraper](https://apify.com/ecomscrape/cardmarket-card-page-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# What does Cardmarket.com Card Details Scraper do?

## Introduction

Cardmarket.com stands as Europe's largest online marketplace for trading card games, serving nearly 500,000 users from 30 countries with approximately 100 million trading offers. For One Piece Card Game enthusiasts, collectors, and traders, accessing accurate pricing and availability data from this marketplace is crucial for making informed purchasing decisions and market analysis.

The challenge many face is manually browsing through thousands of One Piece card listings to gather pricing information, track market trends, or compare seller offerings. This time-consuming process becomes particularly inefficient when monitoring multiple cards or analyzing market movements across different card variants and conditions.

## Scraper Overview

The Cardmarket One Piece Card Details Scraper is a specialized tool designed to automatically extract comprehensive product information from individual card listing pages on Cardmarket.com. This scraper efficiently processes One Piece card URLs and delivers structured data including pricing, seller information, product details, and market statistics.

Key advantages of this scraper include its ability to handle multiple card variations, extract seller-specific data for comparison shopping, and provide detailed product categorization. The tool is particularly valuable for card shop owners, collectors tracking portfolio values, market researchers analyzing pricing trends, and automated trading systems requiring real-time market data.

Primary users include professional card dealers, collectors managing large inventories, market analysts studying TCG economics, and developers building card trading applications or price comparison tools.

## Input and Output Details

### Input Format

Example url 1: [https://www.cardmarket.com/en/OnePiece/Products/Singles/Emperors-in-the-New-World/Shanks-OP09-004-V1](https://www.cardmarket.com/en/OnePiece/Products/Singles/Emperors-in-the-New-World/Shanks-OP09-004-V1)

Example url 2: [https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/CaponeGangBege-OP11-101-V1](https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/CaponeGangBege-OP11-101-V1)

Example url 3: [https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/Charlotte-Pudding-OP11-070-V1](https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/Charlotte-Pudding-OP11-070-V1)

Example Screenshot of product information page:

![](https://images.apifyusercontent.com/skEG3r7kfcYj_XHoViJet9-KEpNZthKjMXJfbpVZ6lg/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9najdmcXFDL1NjcmVlbnNob3QtZnJvbS0yMDI1LTAxLTA2LTExLTI2LTE5LnBuZw.webp)

The scraper accepts a JSON configuration containing an array of Cardmarket.com product URLs. Each URL must point to a specific One Piece card product page, following the format:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": false
  },
  "urls": [ // Links to product information pages.
    "https://www.cardmarket.com/en/OnePiece/Products/Singles/Emperors-in-the-New-World/Shanks-OP09-004-V1",
    "https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/CaponeGangBege-OP11-101-V1",
    "https://www.cardmarket.com/en/OnePiece/Products/Singles/A-Fist-of-Divine-Speed/Charlotte-Pudding-OP11-070-V1"
  ]
}
```

**Input Explain**

- **URLs** - Links to product information pages. You can paste URLs one at a time or use the Bulk Edit section to add a prepared list.
- **Limit the number of retries** - Maximum number of retries for each URL when collecting data when an unexpected error occurs.
- **Proxy configuration** - Add a proxy to ensure that during the data collection process, you are not detected as a bot.

**Output:**

You get the output from the Cardmarket.com Card Details Page Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of product information
  {
    "id": "Shanks-OP09-004-V1",
    "url": "https://www.cardmarket.com/en/OnePiece/Products/Singles/Emperors-in-the-New-World/Shanks-OP09-004-V1",
    "title": "Shanks (OP09-004) (V.1)",
    "categories": [
      {
        "url": "https://www.cardmarket.com/en/OnePiece",
        "text": "Home"
      },
      {
        "url": "https://www.cardmarket.com/en/OnePiece/Products",
        "text": "Products (One Piece)"
      },
      {
        "url": "https://www.cardmarket.com/en/OnePiece/Products/Singles",
        "text": "Singles"
      },
      {
        "url": "https://www.cardmarket.com/en/OnePiece/Products/Singles/Emperors-in-the-New-World",
        "text": "Emperors in the New World"
      },
      {
        "url": null,
        "text": "Shanks (OP09-004) (V.1)"
      }
    ],
    "image_url": "https://product-images.s3.cardmarket.com/1621/OP09/802863/802863.jpg",
    "info": [
      {
        "key": "Rarity",
        "data": "Super Rare"
      },
      {
        "key": "Number",
        "data": "004"
      },
      {
        "key": "Printed in",
        "data": [
          {
            "text": "Emperors in the New World",
            "link": "https://www.cardmarket.com/en/OnePiece/Expansions/Emperors-in-the-New-World"
          }
        ]
      },
      {
        "key": "Reprints",
        "data": [
          {
            "text": "Show Versions (7)",
            "link": "https://www.cardmarket.com/en/OnePiece/Cards/Shanks-OP09-004/Versions"
          },
          {
            "text": "Show Offers",
            "link": "https://www.cardmarket.com/en/OnePiece/Cards/Shanks-OP09-004"
          }
        ]
      },
      {
        "key": "Available items",
        "data": 1634
      },
      {
        "key": "From",
        "data": {
          "price": 0.74,
          "currency": "€"
        }
      },
      {
        "key": "Price Trend",
        "data": {
          "price": 1.31,
          "currency": "€"
        }
      },
      {
        "key": "30-days average price",
        "data": {
          "price": 2.28,
          "currency": "€"
        }
      },
      {
        "key": "7-days average price",
        "data": {
          "price": 1.9,
          "currency": "€"
        }
      },
      {
        "key": "1-day average price",
        "data": {
          "price": 1.51,
          "currency": "€"
        }
      }
    ],
    "avg_price_line": [
      {
        "date": "07.12.2024",
        "avg_price": 4.06
      },
      {
        "date": "08.12.2024",
        "avg_price": 4
      },
      {
        "date": "09.12.2024",
        "avg_price": 3.78
      },
      {
        "date": "10.12.2024",
        "avg_price": 3.81
      },
      {
        "date": "11.12.2024",
        "avg_price": 3.36
      },
      {
        "date": "12.12.2024",
        "avg_price": 3.19
      },
      {
        "date": "13.12.2024",
        "avg_price": 2.38
      },
      {
        "date": "14.12.2024",
        "avg_price": 2.21
      },
      {
        "date": "15.12.2024",
        "avg_price": 2.02
      },
      {
        "date": "16.12.2024",
        "avg_price": 2.19
      },
      {
        "date": "17.12.2024",
        "avg_price": 2.15
      },
      {
        "date": "18.12.2024",
        "avg_price": 1.95
      },
      {
        "date": "19.12.2024",
        "avg_price": 1.94
      },
      {
        "date": "20.12.2024",
        "avg_price": 1.95
      },
      {
        "date": "21.12.2024",
        "avg_price": 1.6
      },
      {
        "date": "22.12.2024",
        "avg_price": 1.7
      },
      {
        "date": "23.12.2024",
        "avg_price": 2.09
      },
      {
        "date": "24.12.2024",
        "avg_price": 1.8
      },
      {
        "date": "25.12.2024",
        "avg_price": 1.79
      },
      {
        "date": "26.12.2024",
        "avg_price": 1.88
      },
      {
        "date": "27.12.2024",
        "avg_price": 1.78
      },
      {
        "date": "28.12.2024",
        "avg_price": 1.74
      },
      {
        "date": "29.12.2024",
        "avg_price": 1.77
      },
      {
        "date": "30.12.2024",
        "avg_price": 2.23
      },
      {
        "date": "31.12.2024",
        "avg_price": 1.92
      },
      {
        "date": "01.01.2025",
        "avg_price": 1.9
      },
      {
        "date": "02.01.2025",
        "avg_price": 1.93
      },
      {
        "date": "03.01.2025",
        "avg_price": 1.78
      },
      {
        "date": "04.01.2025",
        "avg_price": 1.91
      },
      {
        "date": "05.01.2025",
        "avg_price": 1.51
      }
    ],
    "seller_data": [
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/dini123",
          "url": "dini123",
          "seller_type": null,
          "sales": 1177,
          "avaiable_items": 325
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "fast shipping"
        },
        "offer": {
          "price": 0.74,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Netherlands",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Putske",
          "url": "Putske",
          "seller_type": null,
          "sales": 1792,
          "avaiable_items": 5158
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.89,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Netherlands",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/SnekieD",
          "url": "SnekieD",
          "seller_type": null,
          "sales": 185,
          "avaiable_items": 38
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.9,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Jasdbor",
          "url": "Jasdbor",
          "seller_type": null,
          "sales": 149,
          "avaiable_items": 137
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.9,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Spain",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/diegofustes19",
          "url": "diegofustes19",
          "seller_type": null,
          "sales": 26,
          "avaiable_items": 811
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.9,
          "currency": "€",
          "total_items": 3
        }
      },
      {
        "seller": {
          "item_location": "Netherlands",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Meixx",
          "url": "Meixx",
          "seller_type": null,
          "sales": 135,
          "avaiable_items": 4
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.95,
          "currency": "€",
          "total_items": 2
        }
      },
      {
        "seller": {
          "item_location": "Netherlands",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Abdel12",
          "url": "Abdel12",
          "seller_type": null,
          "sales": 2157,
          "avaiable_items": 375
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.99,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Romania",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/tibicoman",
          "url": "tibicoman",
          "seller_type": null,
          "sales": 146,
          "avaiable_items": 15
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.99,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Jimboo",
          "url": "Jimboo",
          "seller_type": null,
          "sales": 20,
          "avaiable_items": 50
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 0.99,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/gocomix",
          "url": "gocomix",
          "seller_type": "professional",
          "sales": 189,
          "avaiable_items": 2113
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Azzarinho91",
          "url": "Azzarinho91",
          "seller_type": null,
          "sales": 173,
          "avaiable_items": 9
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Alex-83",
          "url": "Alex-83",
          "seller_type": null,
          "sales": 142,
          "avaiable_items": 10
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/albanomartinez",
          "url": "albanomartinez",
          "seller_type": null,
          "sales": 99,
          "avaiable_items": 52
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "From booster to sleeve"
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/DarkDecipio",
          "url": "DarkDecipio",
          "seller_type": null,
          "sales": 89,
          "avaiable_items": 59
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/CornaDio",
          "url": "CornaDio",
          "seller_type": null,
          "sales": 72,
          "avaiable_items": 293
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Slovakia",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Mildoj90",
          "url": "Mildoj90",
          "seller_type": null,
          "sales": 53,
          "avaiable_items": 542
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 2
        }
      },
      {
        "seller": {
          "item_location": "France",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Fabinours",
          "url": "Fabinours",
          "seller_type": null,
          "sales": 41,
          "avaiable_items": 7
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Sleeved"
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Belgium",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Samyn73",
          "url": "Samyn73",
          "seller_type": null,
          "sales": 18,
          "avaiable_items": 8
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/akaflower",
          "url": "akaflower",
          "seller_type": null,
          "sales": 5,
          "avaiable_items": 1601
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Cata9611",
          "url": "Cata9611",
          "seller_type": null,
          "sales": 5,
          "avaiable_items": 10
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.0,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Netherlands",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Raymond078",
          "url": "Raymond078",
          "seller_type": null,
          "sales": 64,
          "avaiable_items": 28
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.19,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Trafalgar32",
          "url": "Trafalgar32",
          "seller_type": null,
          "sales": 39,
          "avaiable_items": 48
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.19,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Ryuuns",
          "url": "Ryuuns",
          "seller_type": null,
          "sales": 139,
          "avaiable_items": 162
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.2,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Samyunique",
          "url": "Samyunique",
          "seller_type": null,
          "sales": 1187,
          "avaiable_items": 2
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Fast Shipping"
        },
        "offer": {
          "price": 1.25,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Glepoke",
          "url": "Glepoke",
          "seller_type": null,
          "sales": 965,
          "avaiable_items": 33
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.28,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Dawidchgo28404",
          "url": "Dawidchgo28404",
          "seller_type": null,
          "sales": 138,
          "avaiable_items": 1
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Booster frisch"
        },
        "offer": {
          "price": 1.29,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/pokemon-tob",
          "url": "pokemon-tob",
          "seller_type": null,
          "sales": 130,
          "avaiable_items": 28
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "more Cards available"
        },
        "offer": {
          "price": 1.29,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Skyser",
          "url": "Skyser",
          "seller_type": null,
          "sales": 115,
          "avaiable_items": 36
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "check out my other cards ;)"
        },
        "offer": {
          "price": 1.29,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Austria",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Astharot",
          "url": "Astharot",
          "seller_type": null,
          "sales": 60,
          "avaiable_items": 128
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.29,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "France",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Maty2174",
          "url": "Maty2174",
          "seller_type": null,
          "sales": 51,
          "avaiable_items": 6
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.29,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Hasenohrkaktus",
          "url": "Hasenohrkaktus",
          "seller_type": null,
          "sales": 328,
          "avaiable_items": 463
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "booster > sleeve"
        },
        "offer": {
          "price": 1.3,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/bermie25",
          "url": "bermie25",
          "seller_type": null,
          "sales": 111,
          "avaiable_items": 3
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.3,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/BossKing",
          "url": "BossKing",
          "seller_type": null,
          "sales": 39,
          "avaiable_items": 7
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.3,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "France",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Juls38",
          "url": "Juls38",
          "seller_type": null,
          "sales": 19,
          "avaiable_items": 621
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "booster to sleeve"
        },
        "offer": {
          "price": 1.3,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/TCGLion",
          "url": "TCGLion",
          "seller_type": null,
          "sales": 66,
          "avaiable_items": 7
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.35,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/icyhot94",
          "url": "icyhot94",
          "seller_type": "professional",
          "sales": 1295,
          "avaiable_items": 347
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.4,
          "currency": "€",
          "total_items": 3
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Venedavi",
          "url": "Venedavi",
          "seller_type": null,
          "sales": 44,
          "avaiable_items": 181
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.4,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/LeonardoBM",
          "url": "LeonardoBM",
          "seller_type": null,
          "sales": 101,
          "avaiable_items": 3
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Look at my other cards :)"
        },
        "offer": {
          "price": 1.45,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/TCGSB",
          "url": "TCGSB",
          "seller_type": null,
          "sales": 63,
          "avaiable_items": 679
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.45,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Cyprus",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Athinax",
          "url": "Athinax",
          "seller_type": null,
          "sales": 1293,
          "avaiable_items": 62
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Cheap Shipping // Booster to Sleeve // TIN"
        },
        "offer": {
          "price": 1.49,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/AzakuraEX",
          "url": "AzakuraEX",
          "seller_type": null,
          "sales": 780,
          "avaiable_items": 15
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.49,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Italy",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Trix91",
          "url": "Trix91",
          "seller_type": null,
          "sales": 4,
          "avaiable_items": 487
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.49,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Spain",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/velazquez43",
          "url": "velazquez43",
          "seller_type": null,
          "sales": 0,
          "avaiable_items": 263
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.49,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "France",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Cartapapa-YUGI",
          "url": "Cartapapa-YUGI",
          "seller_type": "powerseller",
          "sales": 27186,
          "avaiable_items": 6094
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "All of OP09 in Stock"
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Yugi-Kaido",
          "url": "Yugi-Kaido",
          "seller_type": null,
          "sales": 360,
          "avaiable_items": 99
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": "Ordner-Ulti"
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/reyko0",
          "url": "reyko0",
          "seller_type": null,
          "sales": 342,
          "avaiable_items": 4346
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 3
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/FFrokRampage",
          "url": "FFrokRampage",
          "seller_type": null,
          "sales": 294,
          "avaiable_items": 162
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Spain",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Xangel98",
          "url": "Xangel98",
          "seller_type": null,
          "sales": 287,
          "avaiable_items": 5
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Switzerland",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/dontbefrech",
          "url": "dontbefrech",
          "seller_type": null,
          "sales": 253,
          "avaiable_items": 148
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      },
      {
        "seller": {
          "item_location": "Germany",
          "name": "https://www.cardmarket.com/en/OnePiece/Users/Kevkotrade1",
          "url": "Kevkotrade1",
          "seller_type": null,
          "sales": 226,
          "avaiable_items": 117
        },
        "product_infomation": {
          "attributes": {
            "card_condition": "NM",
            "lang": "english"
          },
          "comments": null
        },
        "offer": {
          "price": 1.5,
          "currency": "€",
          "total_items": 1
        }
      }
    ]
  }, // ... Many other product details
]
```

The scraper returns structured data containing eight key fields:

**ID**: The unique internal identifier assigned by Cardmarket to the specific card product. This serves as a permanent reference for the card across the platform and enables tracking price history or linking to related products.

**URL**: The complete web address of the scraped product page. This provides direct access back to the original listing and enables verification of scraped data accuracy.

**Title**: The full product name including card name, set identifier, rarity, and version information. This field contains essential product identification details for inventory management and search functionality.

**Categories**: Hierarchical categorization showing the card's classification within Cardmarket's taxonomy (e.g., One Piece > Singles > Set Name). This enables automated sorting and filtering in databases or applications.

**Image URL**: Direct link to the primary product image hosted on Cardmarket's servers. This provides visual reference and can be used for automated catalog generation or product displays.

**Info**: Comprehensive product specifications including card type, rarity level, set information, artist credits, and any special attributes or abilities. This field contains the detailed card description and game-relevant information.

**Average Price Line**: Current market pricing data including average selling price, price trends, and potentially price history information. This critical field enables market analysis and automated pricing decisions.

**Seller Data**: Detailed information about current sellers offering this card, including seller ratings, individual pricing, card conditions, shipping costs, and availability quantities. This data enables comparison shopping and seller evaluation for purchasing decisions.

## Usage Guide

To use the scraper effectively, start by collecting the specific Cardmarket URLs for One Piece cards you want to analyze. Navigate to the desired card pages on Cardmarket.com and copy the complete URLs, ensuring they follow the correct format.

Configure the input JSON with your URLs, setting appropriate retry limits based on your data collection volume. For large-scale operations, consider enabling proxy usage to maintain consistent access. Submit the configuration and monitor the extraction process for any failed URLs that may require manual verification.

Best practices include validating URLs before submission, processing cards in reasonable batches to avoid overwhelming the target site, and implementing appropriate delays between requests. Handle extraction errors by reviewing failed URLs and checking for page structure changes that might affect the scraper's performance.

## Benefits and Applications

This scraper delivers significant time savings by automating what would otherwise require hours of manual data collection. A single execution can process dozens of card listings in minutes, providing structured data ready for analysis or integration into larger systems.

Practical applications include building automated price monitoring systems for card portfolios, creating comprehensive market analysis reports, developing price comparison tools for consumers, and powering inventory management systems for card retailers. The structured output enables integration with spreadsheet applications, databases, or custom trading algorithms.

For businesses, this tool provides competitive intelligence through seller analysis, market trend identification, and automated inventory valuation. Collectors benefit from portfolio tracking capabilities and informed purchasing decisions based on comprehensive market data.

## Conclusion

The Cardmarket One Piece Card Details Scraper transforms manual data collection into an automated, efficient process that delivers comprehensive market intelligence. By providing structured access to Cardmarket's extensive One Piece card database, this tool empowers users to make data-driven decisions in the dynamic trading card market.

Ready to streamline your One Piece card market analysis? Deploy this scraper to start extracting valuable market data and gain competitive advantages in your trading and collecting activities.

# Relate Actors

[**Cardmarket.com Trend Scraper**](https://apify.com/ecomscrape/cardmarket-trend-scraper): A powerful tool designed to extract trend data directly from the Cardmarket platform

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Cardmarket.com Card Details Page Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.