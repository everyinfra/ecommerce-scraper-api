# Shopee API

[English](#english) · [中文](#中文)

## English

This repo reads public Shopee data with Python or curl. You can search products by keyword, read product details, and list a shop's products. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 to $6.40 per 1,000 calls, and failed calls are not charged. All 10 capabilities: <https://everyinfra.com/en/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/shopee
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "camping chair" --out products.csv
python main.py product "<product url>" --out product.json
python main.py shop <shop_id> --out shop_products.csv
```

- The examples use the Singapore site (`country=sg`). To use another site, change `country` to id, sg, my, th, ph, vn, br, tw, mx, co or cl. The default is Indonesia. Prices come in that site's currency.
- For `product`, pass the `url` from a `search` result. The path must contain i.<shop id>.<item id>. The site is read from the link.
- For `shop`, pass the `shop_id` from a `search` result, or the shop's username. It returns the shop's products, not shop reviews.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"shopee","action":"search","params":{"keyword":"camping chair","country":"sg"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `product_detail` and `shop` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $6.40 |
| `product_detail` | $1.39 |
| `shop` | $1.39 |

- Billing is per call, about $0.0014 to $0.0064 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 1 Shopee capabilities are on the platform page: <https://everyinfra.com/en/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_pricing>

### All endpoints and prices

10 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $6.40 |
| Details | `profile` | $5.60 |
| Shop | `shop` | $1.39 |
| Product details | `product_detail` | $1.39 |
| Shop details | `shop_info` | $0.56 |
| Product specs | `product_specs` | $0.56 |
| Category tree | `categories` | $0.56 |
| Trending searches | `trending_searches` | $0.56 |
| Search suggestions | `search_suggest` | $0.56 |
| Reviews | `reviews` | $13.07 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `shop_id` | Shop ID. |
| `item_id` | Item ID. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `image_url` | Image link. |
| `price` | Price as a number without a currency symbol; see currency. |
| `discount_pct` | Discount percentage. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `location` | Location description passed through as is; the format varies by platform. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/shopee-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_fields_search>

#### `product_detail` (product details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `price` | Price as a number without a currency symbol; see currency. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `discount` | Discount description. |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `shop_name` | Shop name. |
| `shop_location` | Shop location. |
| `variants` | Product variants (options such as color or size). |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/shopee-api/product_detail?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_fields_product_detail>

#### `shop` (shop)

| Field | Meaning |
|---|---|
| `shop_id` | Shop ID. |
| `item_id` | Item ID. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `image_url` | Image link. |
| `price` | Price as a number without a currency symbol; see currency. |
| `discount_pct` | Discount percentage. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `is_mall` | Whether the shop is an official Shopee Mall store. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/shopee-api/shop?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_fields_shop>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "camping chair" --out products.csv` | 2026-11-25 12:39 | 20 | $0.006403 |
| `python main.py product "<product url>" --out product.json` | 2026-11-25 12:39 | 1 | $0.001389 |
| `python main.py shop <shop_id> --out shop_products.csv` | 2026-11-25 12:39 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Shopee 公开数据：按关键词搜商品，读商品详情，看店铺里的商品。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39 到 $6.40，失败不收费。这个平台全部 10 个接口：<https://everyinfra.com/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/shopee
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "camping chair" --out products.csv
python main.py product "<商品链接>" --out product.json
python main.py shop <shop_id> --out shop_products.csv
```

- 示例都在新加坡站（`country=sg`）；换站点改 `country`，可选 id、sg、my、th、ph、vn、br、tw、mx、co、cl，不传默认印尼站。价格按该站点的币种返回。
- `product` 传 `search` 结果里的 `url`，路径里要有 i.<店铺 ID>.<商品 ID>；站点从链接自动识别。
- `shop` 传 `search` 结果里的 `shop_id`，也可以传店铺用户名；返回店内商品，不是店铺评价。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"shopee","action":"search","params":{"keyword":"camping chair","country":"sg"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`product_detail`、`shop` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $6.40 |
| 商品详情 | `product_detail` | $1.39 |
| 店铺资料 | `shop` | $1.39 |

- 按调用次数计费，每次约 $0.0014 到 $0.0064。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 10 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $6.40 |
| 主页或对象详情 | `profile` | $5.60 |
| 店铺资料 | `shop` | $1.39 |
| 商品详情 | `product_detail` | $1.39 |
| 店铺概况 | `shop_info` | $0.56 |
| 商品资料 | `product_specs` | $0.56 |
| 类目表 | `categories` | $0.56 |
| 热搜词 | `trending_searches` | $0.56 |
| 搜索联想词 | `search_suggest` | $0.56 |
| 评价 | `reviews` | $13.07 |

每个接口的参数和返回字段：<https://everyinfra.com/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `shop_id` | 店铺 ID。 |
| `item_id` | 商品 ID。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `image_url` | 图片链接。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `discount_pct` | 折扣百分比。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/shopee-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_fields_search>

#### `product_detail`（商品详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `discount` | 折扣说明。 |
| `rating` | 评分。 |
| `shop_name` | 店铺名。 |
| `shop_location` | 店铺所在地。 |
| `variants` | 规格变体。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/shopee-api/product_detail?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_fields_product_detail>

#### `shop`（店铺资料）

| 字段 | 含义 |
|---|---|
| `shop_id` | 店铺 ID。 |
| `item_id` | 商品 ID。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `image_url` | 图片链接。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `discount_pct` | 折扣百分比。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `rating` | 评分。 |
| `is_mall` | 是否为 Shopee Mall 官方店。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/shopee-api/shop?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_fields_shop>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "camping chair" --out products.csv` | 2026-11-25 12:39 | 20 | $0.006403 |
| `python main.py product "<商品链接>" --out product.json` | 2026-11-25 12:39 | 1 | $0.001389 |
| `python main.py shop <shop_id> --out shop_products.csv` | 2026-11-25 12:39 | 20 | $0.001389 |

`product_detail` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "55766383934",
  "text": "✅【All items SG Stock】\n👍100% Brand new High quality\n⏰ Shippin…",
  "price": 16.9,
  "currency": "SGD",
  "rating": 5,
  "shop_name": "Simple-Living",
  "rating_scale": 5
}
```
