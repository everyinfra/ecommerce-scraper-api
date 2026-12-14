# Etsy API

[English](#english) · [中文](#中文)

## English

This repo reads public Etsy data with Python or curl. You can search Etsy listings by keyword and read a listing's details and a shop's profile. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 5 capabilities: <https://everyinfra.com/en/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/etsy
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "handmade mug" --out listings.csv
python main.py item "<listing url>" --out item.json
python main.py shop GlassMystique
```

- For `item`, pass a full /listing/<id>/ link. The `url` from a `search` result works.
- For `shop`, pass the shop name or https://www.etsy.com/shop/<name>.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"etsy","action":"search","params":{"keyword":"handmade mug"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `product_detail` and `shop` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `product_detail` | $1.39 |
| `shop` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 2 Etsy capabilities are on the platform page: <https://everyinfra.com/en/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_pricing>

### All endpoints and prices

5 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| Shop | `shop` | $1.39 |
| Product details | `product_detail` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `listing_id` | Listing ID. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `price` | Price as a number without a currency symbol; see currency. |
| `list_price` | List price. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `shop_id` | Shop ID. |
| `shop_name` | Shop name. |
| `shop_rating` | Shop rating. |
| `shop_review_count` | Number of reviews for the shop. |
| `on_sale` | Whether the item is on sale. |
| `free_shipping` | Whether shipping is free. |
| `is_digital` | Whether the item is a digital product (a download, no shipping needed). |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/etsy-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_fields_search>

#### `product_detail` (product details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `currency` | Currency code of the price (for example CNY, USD). |
| `in_stock_quantity` | Quantity in stock. |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `shop_id` | Shop ID. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/etsy-api/product_detail?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_fields_product_detail>

#### `shop` (shop)

| Field | Meaning |
|---|---|
| `shop_id` | Shop ID. |
| `shop_name` | Shop name. |
| `shop_url` | Shop link. |
| `is_star_seller` | Whether the shop is an Etsy Star Seller (meets shipping and service standards). |
| `on_etsy_since` | When the shop opened. |
| `location` | Location description passed through as is; the format varies by platform. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/etsy-api/shop?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_fields_shop>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "handmade mug" --out listings.csv` | 2026-11-29 18:54 | 20 | $0.001389 |
| `python main.py item "<listing url>" --out item.json` | 2026-11-29 18:54 | 1 | $0.001389 |
| `python main.py shop GlassMystique` | 2026-11-29 18:54 | 1 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Etsy 公开数据：按关键词搜商品，读商品详情和店铺资料。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 5 个接口：<https://everyinfra.com/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/etsy
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "handmade mug" --out listings.csv
python main.py item "<商品链接>" --out item.json
python main.py shop GlassMystique
```

- `item` 传 /listing/<ID>/ 开头的完整商品链接，可用 `search` 结果里的 `url`。
- `shop` 传店铺短名或 https://www.etsy.com/shop/<店名>。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"etsy","action":"search","params":{"keyword":"handmade mug"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`product_detail`、`shop` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 商品详情 | `product_detail` | $1.39 |
| 店铺资料 | `shop` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 5 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| 店铺资料 | `shop` | $1.39 |
| 商品详情 | `product_detail` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `listing_id` | 商品 ID。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `list_price` | 标价。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `shop_id` | 店铺 ID。 |
| `shop_name` | 店铺名。 |
| `shop_rating` | 店铺评分。 |
| `shop_review_count` | 店铺评价数。 |
| `on_sale` | 是否在促销。 |
| `free_shipping` | 是否包邮。 |
| `is_digital` | 是否为数字商品（下载类，无需物流）。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/etsy-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_fields_search>

#### `product_detail`（商品详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `in_stock_quantity` | 库存数量。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `shop_id` | 店铺 ID。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/etsy-api/product_detail?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_fields_product_detail>

#### `shop`（店铺资料）

| 字段 | 含义 |
|---|---|
| `shop_id` | 店铺 ID。 |
| `shop_name` | 店铺名。 |
| `shop_url` | 店铺链接。 |
| `is_star_seller` | 是否为 Etsy 星级卖家认证（发货与服务达标）。 |
| `on_etsy_since` | 店铺开设时间。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/etsy-api/shop?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_fields_shop>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "handmade mug" --out listings.csv` | 2026-11-29 18:54 | 20 | $0.001389 |
| `python main.py item "<商品链接>" --out item.json` | 2026-11-29 18:54 | 1 | $0.001389 |
| `python main.py shop GlassMystique` | 2026-11-29 18:54 | 1 | $0.001389 |

`product_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "4595955596",
  "text": "Highlights\n:host{box-sizing:border-box}:host *,:host ::after…",
  "currency": "USD",
  "review_count": 2
}
```
