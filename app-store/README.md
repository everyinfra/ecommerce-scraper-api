# App Store API

[English](#english) · [中文](#中文)

## English

This repo reads public App Store data with Python or curl. You can search apps by keyword and read an app's details and user reviews. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 7 capabilities: <https://everyinfra.com/en/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/app-store
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "habit tracker" --out apps.csv
python main.py app <app id> --out app.json
python main.py reviews <app id> --out reviews.csv
```

- For `app` and `reviews`, pass the numeric app ID: the `app_id` from a `search` result, the digits after id in an app link. It is not a Bundle ID like com.example.app.
- `--country` picks the storefront (lowercase, such as us or jp), default us. An app listed in one storefront may not be in another.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"app_store","action":"search","params":{"keyword":"habit tracker"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile` and `reviews` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `reviews` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 4 App Store capabilities are on the platform page: <https://everyinfra.com/en/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_pricing>

### All endpoints and prices

7 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| App keyword rankings | `keywords_for_app` | $11.51 |
| Bulk metrics | `bulk_metrics` | $11.51 |
| Competitors | `competitors` | $11.51 |
| Keyword intersection | `keyword_intersection` | $11.51 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `app_id` | Numeric App Store ID. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `bundle_id` | App bundle ID (com.xxx.yyy), the unique identifier on the development side. |
| `developer` | Developer name. |
| `developer_url` | Link to the developer page. |
| `description` | Summary or description, usually shorter than text. |
| `release_notes` | Update notes. |
| `version` | Version number. |
| `price` | Price as a number without a currency symbol; see currency. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `formatted_price` | Price display text (such as Free, or an amount with a currency symbol). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `current_version_rating` | Rating of the current version. |
| `current_version_rating_count` | Number of ratings for the current version. |
| `content_rating` | Age rating. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `icon_url` | App icon. |
| `min_os` | Minimum operating system version required. |
| `file_size_bytes` | Size of the installation package, in bytes. |
| `released_at` | Time of first release on the store. |
| `updated_at` | Time of the latest update. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `genres` | Categories the app belongs to, as written in the App Store; the field is absent when there are none. |
| `languages` | List of languages the app supports, as written in the App Store; the field is absent when there are none. |
| `screenshot_urls` | Array of app screenshot links, in the order the store shows them; the field is absent when there are none. |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/app-store-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `app_id` | Numeric App Store ID. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `bundle_id` | App bundle ID (com.xxx.yyy), the unique identifier on the development side. |
| `developer` | Developer name. |
| `developer_url` | Link to the developer page. |
| `description` | Summary or description, usually shorter than text. |
| `release_notes` | Update notes. |
| `version` | Version number. |
| `price` | Price as a number without a currency symbol; see currency. |
| `currency` | Currency code of the price (for example CNY, USD). |
| `formatted_price` | Price display text (such as Free, or an amount with a currency symbol). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `current_version_rating` | Rating of the current version. |
| `current_version_rating_count` | Number of ratings for the current version. |
| `content_rating` | Age rating. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `icon_url` | App icon. |
| `min_os` | Minimum operating system version required. |
| `file_size_bytes` | Size of the installation package, in bytes. |
| `released_at` | Time of first release on the store. |
| `updated_at` | Time of the latest update. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `genres` | Categories the app belongs to, as written in the App Store; the field is absent when there are none. |
| `languages` | List of languages the app supports, as written in the App Store; the field is absent when there are none. |
| `screenshot_urls` | Array of app screenshot links, in the order the store shows them; the field is absent when there are none. |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/app-store-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `rating` | Rating. **The scale varies by platform**: rating_scale on the same row gives the maximum (usually 5; Booking, Douban, iQIYI and NAVER use 10). |
| `author` | Review author. |
| `app_version` | Version number. |
| `helpful_count` | Number of times the review was marked helpful. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `app_id` | Numeric App Store ID. |
| `app_name` | App name. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `rating_scale` | Maximum of rating in the same row: 5 for five-star scales, 10 for ten-point scales. |

All parameters and fields: <https://everyinfra.com/en/app-store-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_fields_reviews>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "habit tracker" --out apps.csv` | 2026-11-25 13:19 | 20 | $0.001389 |
| `python main.py app <app id> --out app.json` | 2026-11-25 13:19 | 1 | $0.001389 |
| `python main.py reviews <app id> --out reviews.csv` | 2026-11-25 13:20 | 30 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 App Store 公开数据：按关键词搜应用，读应用详情和用户评价。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 7 个接口：<https://everyinfra.com/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/app-store
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "habit tracker" --out apps.csv
python main.py app <应用 ID> --out app.json
python main.py reviews <应用 ID> --out reviews.csv
```

- `app` 和 `reviews` 传数字应用 ID，用 `search` 结果里的 `app_id`，即应用链接里 id 后面的数字；不是 com.example.app 这种 Bundle ID。
- `--country` 选店面国家（小写，如 us、jp），默认 us；同一应用在别的店面不一定上架。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"app_store","action":"search","params":{"keyword":"habit tracker"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 7 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| App 关键词排名 | `keywords_for_app` | $11.51 |
| 批量 App 排名指标 | `bulk_metrics` | $11.51 |
| 竞品应用 | `competitors` | $11.51 |
| 多个 App 共同关键词 | `keyword_intersection` | $11.51 |

每个接口的参数和返回字段：<https://everyinfra.com/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `app_id` | App Store 数字 ID。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `bundle_id` | 应用包名（com.xxx.yyy），开发侧唯一标识。 |
| `developer` | 开发者名称。 |
| `developer_url` | 开发者页链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `release_notes` | 更新说明。 |
| `version` | 版本号。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `formatted_price` | 价格展示文本（如「免费」或带币种符号的金额）。 |
| `rating` | 评分。 |
| `rating_count` | 参与评分的人数。 |
| `current_version_rating` | 当前版本的评分。 |
| `current_version_rating_count` | 当前版本的评分人数。 |
| `content_rating` | 年龄分级。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `icon_url` | 应用图标。 |
| `min_os` | 最低系统版本要求。 |
| `file_size_bytes` | 安装包大小，字节。 |
| `released_at` | 首次上架时间。 |
| `updated_at` | 最近更新时间。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `genres` | 应用所属的分类，按 App Store 原文；没有时不出现这个字段。 |
| `languages` | 应用支持的语言列表，按 App Store 原文；没有时不出现这个字段。 |
| `screenshot_urls` | 应用截图链接数组，按商店展示顺序；没有时不出现这个字段。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/app-store-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `app_id` | App Store 数字 ID。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `bundle_id` | 应用包名（com.xxx.yyy），开发侧唯一标识。 |
| `developer` | 开发者名称。 |
| `developer_url` | 开发者页链接。 |
| `description` | 简介或描述，通常比 text 短。 |
| `release_notes` | 更新说明。 |
| `version` | 版本号。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `formatted_price` | 价格展示文本（如「免费」或带币种符号的金额）。 |
| `rating` | 评分。 |
| `rating_count` | 参与评分的人数。 |
| `current_version_rating` | 当前版本的评分。 |
| `current_version_rating_count` | 当前版本的评分人数。 |
| `content_rating` | 年龄分级。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `icon_url` | 应用图标。 |
| `min_os` | 最低系统版本要求。 |
| `file_size_bytes` | 安装包大小，字节。 |
| `released_at` | 首次上架时间。 |
| `updated_at` | 最近更新时间。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `genres` | 应用所属的分类，按 App Store 原文；没有时不出现这个字段。 |
| `languages` | 应用支持的语言列表，按 App Store 原文；没有时不出现这个字段。 |
| `screenshot_urls` | 应用截图链接数组，按商店展示顺序；没有时不出现这个字段。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/app-store-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `rating` | 评分。 |
| `author` | 评价作者。 |
| `app_version` | 版本号。 |
| `helpful_count` | 评价被标「有帮助」次数。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `app_id` | App Store 数字 ID。 |
| `app_name` | 应用名称。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `rating_scale` | 上一列 `rating` 的满分。 |

完整参数和字段：<https://everyinfra.com/app-store-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_fields_reviews>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "habit tracker" --out apps.csv` | 2026-11-25 13:19 | 20 | $0.001389 |
| `python main.py app <应用 ID> --out app.json` | 2026-11-25 13:19 | 1 | $0.001389 |
| `python main.py reviews <应用 ID> --out reviews.csv` | 2026-11-25 13:20 | 30 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "description": "Meet your new self-care best friend! Finch is a self-care pe…",
  "price": 0,
  "currency": "USD",
  "rating": 4.95,
  "rating_count": 779086,
  "current_version_rating_count": 779086,
  "category": "Health & Fitness",
  "updated_at": "2026-11-20T18:04:01+00:00",
  "rating_scale": 5
}
```
