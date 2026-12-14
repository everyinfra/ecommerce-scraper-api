# Amazon API

[English](#english) · [中文](#中文)

## English

This repo reads public Amazon data with Python or curl. You can search products by keyword, read product details and customer reviews, and get a category's best sellers list. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 to $2.24 per 1,000 calls, and failed calls are not charged. All 17 capabilities: <https://everyinfra.com/en/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/amazon
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "camping tent" --out products.csv
python main.py product "<product url>" --out product.json
python main.py reviews "<product url>" --out reviews.csv
python main.py bestsellers "https://www.amazon.com/Best-Sellers-Sports-Outdoors/zgbs/sporting-goods" --out bestsellers.csv
```

- Take the product link from the `url` field of a `search` result, for example https://www.amazon.com/dp/<ASIN>.
- For `bestsellers`, pass the full link of an Amazon best sellers category page (it contains /zgbs/). Open a category on amazon.com/Best-Sellers to get it.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"amazon","action":"search","params":{"keyword":"camping tent"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile`, `reviews`, and `bestsellers` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $2.24 |
| `profile` | $1.39 |
| `reviews` | $1.39 |
| `bestsellers` | $1.39 |

- Billing is per call, about $0.0014 to $0.0022 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 6 Amazon capabilities are on the platform page: <https://everyinfra.com/en/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_pricing>

### All endpoints and prices

17 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $2.24 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Bestsellers | `bestsellers` | $1.39 |
| Sellers | `sellers` | $1.39 |
| Ranked keywords | `ranked_keywords` | $280.00 |
| Competing products | `product_competitors` | $11.51 |
| Keyword search volume | `bulk_search_volume` | $11.51 |
| Rank overview | `rank_overview` | $11.51 |
| Keyword intersections | `keyword_intersections` | $11.51 |
| Product offers | `product_offers` | $5.60 |
| Seller products | `seller_products` | $8.96 |
| Product stock | `product_stock` | $5.60 |
| Category products | `category_products` | $8.96 |
| Seller reviews | `seller_reviews` | $1.39 |
| Search suggestions | `search_suggest` | $0.56 |
| Category tree | `categories` | $0.56 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `asin` | Amazon Standard Identification Number, the product's unique ID within a store. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `brand` | Brand. |
| `price` | Price as a number without a currency symbol; see currency. |
| `list_price` | List (strike-through) price. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `in_stock` | Whether the product is in stock. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `image_url` | Image link. |
| `is_amazon_choice` | Whether the product carries the Amazon's Choice badge. |
| `seller_name` | Seller name. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `images` | Array of image links in the platform's display order; absent when there are no images. |
| `features` | Bullet-point feature list from the product page (search, profile), as written; absent when there is none. |
| `bestseller_ranks` | Best Sellers ranks (search, profile): each item has rank and category, one entry per category; the rank at read time, not a sales figure. |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `description` | Summary or description, usually shorter than text. |

All parameters and fields: <https://everyinfra.com/en/amazon-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `asin` | Amazon Standard Identification Number, the product's unique ID within a store. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `brand` | Brand. |
| `price` | Price as a number without a currency symbol; see currency. |
| `list_price` | List (strike-through) price. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `in_stock` | Whether the product is in stock. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `image_url` | Image link. |
| `is_amazon_choice` | Whether the product carries the Amazon's Choice badge. |
| `seller_name` | Seller name. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `images` | Array of image links in the platform's display order; absent when there are no images. |
| `features` | Bullet-point feature list from the product page (search, profile), as written; absent when there is none. |
| `bestseller_ranks` | Best Sellers ranks (search, profile): each item has rank and category, one entry per category; the rank at read time, not a sales figure. |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/amazon-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `review_id` | Review ID. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `helpful_count` | How many times the review was marked helpful. |
| `is_verified_purchase` | Whether the review is from a verified purchase. |
| `is_vine` | Whether the review comes from the Vine program (the platform sends the product for testing, and the review is labeled as such). |
| `variant` | Product variant the review refers to. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `url` | Link to the record on the platform. |
| `author_name` | Reviewer's public display name (reviews), taken from the reviewer's public profile; may be empty. |
| `author_id` | Reviewer's public Amazon profile ID (reviews); may be empty. |
| `author_avatar_url` | Avatar link from the reviewer's public profile (reviews); may be empty or a default avatar. |
| `product_asin` | Product ASIN. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/amazon-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_fields_reviews>

#### `bestsellers` (bestsellers)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `rank` | Category rank (BSR). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |
| `price` | Price as a number without a currency symbol; see currency. |

All parameters and fields: <https://everyinfra.com/en/amazon-api/bestsellers?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_fields_bestsellers>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "camping tent" --out products.csv` | 2026-11-25 12:09 | 8 | $0.002236 |
| `python main.py product "<product url>" --out product.json` | 2026-11-25 12:10 | 1 | $0.001389 |
| `python main.py reviews "<product url>" --out reviews.csv` | 2026-11-25 12:11 | 10 | $0.001389 |
| `python main.py bestsellers "https://www.amazon.com/Best-Sellers-Sports-Outdoors/zgbs/sporting-goods" --out bestsellers.csv` | 2026-11-25 12:11 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Amazon 公开数据：按关键词搜商品，读商品详情和买家评价，看类目畅销榜。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39 到 $2.24，失败不收费。这个平台全部 17 个接口：<https://everyinfra.com/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/amazon
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "camping tent" --out products.csv
python main.py product "<商品链接>" --out product.json
python main.py reviews "<商品链接>" --out reviews.csv
python main.py bestsellers "https://www.amazon.com/Best-Sellers-Sports-Outdoors/zgbs/sporting-goods" --out bestsellers.csv
```

- 商品链接用 `search` 结果里的 `url`，形如 https://www.amazon.com/dp/<ASIN>。
- `bestsellers` 传 Amazon 类目畅销榜的完整链接（链接里带 /zgbs/），在 amazon.com/Best-Sellers 页面点进类目就能拿到。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"amazon","action":"search","params":{"keyword":"camping tent"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews`、`bestsellers` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $2.24 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 畅销榜 | `bestsellers` | $1.39 |

- 按调用次数计费，每次约 $0.0014 到 $0.0022。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 17 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $2.24 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 畅销榜 | `bestsellers` | $1.39 |
| 卖家搜索 | `sellers` | $1.39 |
| 关键词排名 | `ranked_keywords` | $280.00 |
| 竞品商品 | `product_competitors` | $11.51 |
| 关键词搜索量 | `bulk_search_volume` | $11.51 |
| 批量商品排名概览 | `rank_overview` | $11.51 |
| 多个商品的共同关键词 | `keyword_intersections` | $11.51 |
| 商品各卖家报价 | `product_offers` | $5.60 |
| 卖家在售商品 | `seller_products` | $8.96 |
| 商品库存件数 | `product_stock` | $5.60 |
| 类目下的商品 | `category_products` | $8.96 |
| 卖家收到的留言 | `seller_reviews` | $1.39 |
| 搜索联想词 | `search_suggest` | $0.56 |
| 类目表 | `categories` | $0.56 |

每个接口的参数和返回字段：<https://everyinfra.com/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `asin` | Amazon 标准识别号，站内唯一商品标识。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `brand` | 品牌。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `list_price` | 划线原价。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `rating_count` | 参与评分的人数。 |
| `in_stock` | 是否有货。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `image_url` | 图片链接。 |
| `is_amazon_choice` | 是否有 Amazon's Choice 标。 |
| `seller_name` | 卖家名称。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `images` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `features` | 商品页上的卖点要点列表（search / profile），按页面原文；没有时没有这个字段。 |
| `bestseller_ranks` | Best Sellers 排名列表（search / profile）：每项含 rank（名次）和 category（所在类目），同一商品在不同类目的名次分开列；是采集时的名次，不是销量。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `description` | 简介或描述，通常比 text 短。 |

完整参数和字段：<https://everyinfra.com/amazon-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `asin` | Amazon 标准识别号，站内唯一商品标识。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `brand` | 品牌。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `list_price` | 划线原价。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `rating_count` | 参与评分的人数。 |
| `in_stock` | 是否有货。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `image_url` | 图片链接。 |
| `is_amazon_choice` | 是否有 Amazon's Choice 标。 |
| `seller_name` | 卖家名称。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `images` | 图片链接数组，按平台展示顺序；没有图片时不出现这个字段。 |
| `features` | 商品页上的卖点要点列表（search / profile），按页面原文；没有时没有这个字段。 |
| `bestseller_ranks` | Best Sellers 排名列表（search / profile）：每项含 rank（名次）和 category（所在类目），同一商品在不同类目的名次分开列；是采集时的名次，不是销量。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/amazon-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `review_id` | 评价 ID。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `helpful_count` | 评价被标「有帮助」次数。 |
| `is_verified_purchase` | 是否为已验证购买的评价。 |
| `is_vine` | 是否为 Vine 计划评价（平台送测，需标注）。 |
| `variant` | 规格变体。 |
| `country` | 国家或地区。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `author_name` | 评论人公开显示的昵称（reviews），来自评论人公开资料，可能为空。 |
| `author_id` | 评论人的 Amazon 公开资料 ID（reviews），可能为空。 |
| `author_avatar_url` | 评论人公开资料里的头像链接（reviews），可能为空或是默认头像。 |
| `product_asin` | 商品 ASIN。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/amazon-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_fields_reviews>

#### `bestsellers`（畅销榜）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `rank` | 类目排名（BSR）。 |
| `rating` | 评分。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |

完整参数和字段：<https://everyinfra.com/amazon-api/bestsellers?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_fields_bestsellers>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "camping tent" --out products.csv` | 2026-11-25 12:09 | 8 | $0.002236 |
| `python main.py product "<商品链接>" --out product.json` | 2026-11-25 12:10 | 1 | $0.001389 |
| `python main.py reviews "<商品链接>" --out reviews.csv` | 2026-11-25 12:11 | 10 | $0.001389 |
| `python main.py bestsellers "https://www.amazon.com/Best-Sellers-Sports-Outdoors/zgbs/sporting-goods" --out bestsellers.csv` | 2026-11-25 12:11 | 20 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "title": "Coleman Sundome Camping Tent with Rainfly, 2/3/4/6 Person Tent Sets Up in 10 Mins, Weatherproof Shelter for Camping, Festivals, Backyard, Sleepovers, & More",
  "brand": "Coleman",
  "price": 81.67,
  "currency": "$",
  "rating": 4.6,
  "rating_count": 23206,
  "category": "Sports & Outdoors > Outdoor Recreation > Camping & Hiking > Tents & Shelters > Tents",
  "rating_scale": 5
}
```
