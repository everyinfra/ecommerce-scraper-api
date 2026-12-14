# Google Play API

[English](#english) · [中文](#中文)

## English

This repo reads public Google Play data with Python or curl. You can search apps by keyword and read an app's details and user reviews. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 9 capabilities: <https://everyinfra.com/en/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/google-play
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "note taking" --out apps.csv
python main.py app <package name> --out app.json
python main.py reviews <package name> --out reviews.csv
```

- For `app` and `reviews`, pass the package name: the `app_id` from a `search` result, for example com.evernote, which is the part after ?id= in a Play Store link. Do not pass the full link.
- `--country` on `search` picks the store country, default us.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- `--pages N` follows `next_page_token` for N pages. Each page counts as one call.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"google_play","action":"search","params":{"keyword":"note taking"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `profile` and `reviews` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `profile` | $1.39 |
| `reviews` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Each page fetched with `--pages` counts as one call.
- Prices for the other 6 Google Play capabilities are on the platform page: <https://everyinfra.com/en/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_pricing>

### All endpoints and prices

9 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Details | `profile` | $1.39 |
| Reviews | `reviews` | $1.39 |
| App keyword rankings | `keywords_for_app` | $11.51 |
| Bulk metrics | `bulk_metrics` | $11.51 |
| Competitors | `competitors` | $11.51 |
| Books | `books` | $0.56 |
| Games | `games` | $0.56 |
| Keyword intersection | `keyword_intersection` | $11.51 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `app_id` | App package name (such as com.example.app); the unique identifier on Google Play. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `summary` | One-line summary of the app. |
| `description` | Summary or description, usually shorter than text. |
| `developer` | Developer name. |
| `developer_email` | Developer contact email (public information on the store page). |
| `developer_website` | Developer website. |
| `score` | App rating, on a 5-point scale. |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `installs` | Displayed install count (such as 1,000,000+). |
| `min_installs` | Lower bound of the install range, as a number. |
| `price` | Price as a number without a currency symbol; see currency. |
| `is_free` | Whether the app is free to download (keywords_for_app). |
| `currency` | Currency code of the price (for example CNY, USD). |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `content_rating` | Content rating. |
| `contains_ads` | Whether the app contains ads. |
| `offers_iap` | Whether the app has in-app purchases. |
| `version` | Version number. |
| `released` | First release date. |
| `updated_at` | Last update time. |
| `android_version` | Minimum Android version required. |
| `icon_url` | App icon. |
| `header_image_url` | Header image of the store page. |
| `privacy_policy` | Privacy policy link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `screenshots` | Array of image links to the store listing's screenshots; absent when there are none. |
| `rating_histogram` | Number of ratings per star level: an object whose keys are "1" to "5" (the star level) and whose values are how many ratings gave that level; absent when not available. |

All parameters and fields: <https://everyinfra.com/en/google-play-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_fields_search>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `app_id` | App package name (such as com.example.app); the unique identifier on Google Play. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `summary` | One-line summary of the app. |
| `description` | Summary or description, usually shorter than text. |
| `developer` | Developer name. |
| `developer_email` | Developer contact email (public information on the store page). |
| `score` | App rating, on a 5-point scale. |
| `rating_count` | Number of people who rated. null means not disclosed, not 0. |
| `review_count` | Number of reviews, for product and business capabilities. null means not disclosed, not 0. |
| `installs` | Displayed install count (such as 1,000,000+). |
| `min_installs` | Lower bound of the install range, as a number. |
| `price` | Price as a number without a currency symbol; see currency. |
| `is_free` | Whether the app is free to download (keywords_for_app). |
| `currency` | Currency code of the price (for example CNY, USD). |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `content_rating` | Content rating. |
| `contains_ads` | Whether the app contains ads. |
| `offers_iap` | Whether the app has in-app purchases. |
| `version` | Version number. |
| `released` | First release date. |
| `updated_at` | Last update time. |
| `android_version` | Minimum Android version required. |
| `icon_url` | App icon. |
| `header_image_url` | Header image of the store page. |
| `privacy_policy` | Privacy policy link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `screenshots` | Array of image links to the store listing's screenshots; absent when there are none. |
| `rating_histogram` | Number of ratings per star level: an object whose keys are "1" to "5" (the star level) and whose values are how many ratings gave that level; absent when not available. |

All parameters and fields: <https://everyinfra.com/en/google-play-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_fields_profile>

#### `reviews` (reviews)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `app_id` | App package name (such as com.example.app); the unique identifier on Google Play. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `score` | App rating, on a 5-point scale. |
| `author_name` | Author's display name. |
| `author_avatar_url` | Reviewer avatar. |
| `thumbs_up` | Number of thumbs up on this review. |
| `url` | Link to the record on the platform. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `app_version` | Current version number. |

All parameters and fields: <https://everyinfra.com/en/google-play-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_fields_reviews>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "note taking" --out apps.csv` | 2026-11-25 13:18 | 20 | $0.001389 |
| `python main.py app <package name> --out app.json` | 2026-11-25 13:18 | 1 | $0.001389 |
| `python main.py reviews <package name> --out reviews.csv` | 2026-11-25 13:18 | 40 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Google Play 公开数据：按关键词搜应用，读应用详情和用户评价。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 9 个接口：<https://everyinfra.com/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/google-play
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "note taking" --out apps.csv
python main.py app <应用包名> --out app.json
python main.py reviews <应用包名> --out reviews.csv
```

- `app` 和 `reviews` 传应用包名，用 `search` 结果里的 `app_id`，形如 com.evernote，即 Play 商店链接 ?id= 后面那段；不要传完整链接。
- `search` 的 `--country` 选店面国家，默认 us。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- `--pages N` 按 `next_page_token` 翻页，每翻一页算一次调用。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"google_play","action":"search","params":{"keyword":"note taking"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`profile`、`reviews` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `--pages` 翻的每一页算一次调用。

### 全部接口和价格

这个平台线上共 9 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 主页或对象详情 | `profile` | $1.39 |
| 评价 | `reviews` | $1.39 |
| App 关键词排名 | `keywords_for_app` | $11.51 |
| 批量 App 排名指标 | `bulk_metrics` | $11.51 |
| 竞品应用 | `competitors` | $11.51 |
| 图书搜索 | `books` | $0.56 |
| 游戏榜单与浏览 | `games` | $0.56 |
| 多个 App 共同关键词 | `keyword_intersection` | $11.51 |

每个接口的参数和返回字段：<https://everyinfra.com/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `app_id` | 应用包名（如 com.example.app），Google Play 的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `summary` | 应用一句话简介。 |
| `description` | 简介或描述，通常比 text 短。 |
| `developer` | 开发者名称。 |
| `developer_email` | 开发者联系邮箱（商店页公开信息）。 |
| `developer_website` | 开发者网站。 |
| `score` | 应用评分，5 分制。 |
| `rating_count` | 参与评分的人数。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `installs` | 安装量展示值（如 1,000,000+），是区间下限不是精确值。 |
| `min_installs` | 安装量区间下限的数值形式。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `is_free` | 是否免费下载。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `content_rating` | 内容分级。 |
| `contains_ads` | 是否含广告。 |
| `offers_iap` | 是否含内购。 |
| `version` | 版本号。 |
| `released` | 首次发布日期。 |
| `updated_at` | 最近更新时间。 |
| `android_version` | 要求的最低 Android 版本。 |
| `icon_url` | 应用图标。 |
| `header_image_url` | 商店页头图。 |
| `privacy_policy` | 隐私政策链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `screenshots` | 商店页截图的图片链接数组；没有时不出现这个字段。 |
| `rating_histogram` | 各星级的评分人数：对象，键是 "1" 到 "5"（星级），值是给这个星级的人数；没有时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/google-play-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_fields_search>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `app_id` | 应用包名（如 com.example.app），Google Play 的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `summary` | 应用一句话简介。 |
| `description` | 简介或描述，通常比 text 短。 |
| `developer` | 开发者名称。 |
| `developer_email` | 开发者联系邮箱（商店页公开信息）。 |
| `score` | 应用评分，5 分制。 |
| `rating_count` | 参与评分的人数。 |
| `review_count` | 评价条数，用于商品/商家类能力。 |
| `installs` | 安装量展示值（如 1,000,000+），是区间下限不是精确值。 |
| `min_installs` | 安装量区间下限的数值形式。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `is_free` | 是否免费下载。 |
| `currency` | 价格币种代码（如 CNY、USD）。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `content_rating` | 内容分级。 |
| `contains_ads` | 是否含广告。 |
| `offers_iap` | 是否含内购。 |
| `version` | 版本号。 |
| `released` | 首次发布日期。 |
| `updated_at` | 最近更新时间。 |
| `android_version` | 要求的最低 Android 版本。 |
| `icon_url` | 应用图标。 |
| `header_image_url` | 商店页头图。 |
| `privacy_policy` | 隐私政策链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `screenshots` | 商店页截图的图片链接数组；没有时不出现这个字段。 |
| `rating_histogram` | 各星级的评分人数：对象，键是 "1" 到 "5"（星级），值是给这个星级的人数；没有时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/google-play-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_fields_profile>

#### `reviews`（评价）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `app_id` | 应用包名（如 com.example.app），Google Play 的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `score` | 应用评分，5 分制。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_avatar_url` | 评价人头像。 |
| `thumbs_up` | 该评价的点赞数。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `app_version` | 当前版本号。 |

完整参数和字段：<https://everyinfra.com/google-play-api/reviews?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_fields_reviews>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "note taking" --out apps.csv` | 2026-11-25 13:18 | 20 | $0.001389 |
| `python main.py app <应用包名> --out app.json` | 2026-11-25 13:18 | 1 | $0.001389 |
| `python main.py reviews <应用包名> --out reviews.csv` | 2026-11-25 13:18 | 40 | $0.001389 |

`profile` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "summary": "Samsung Notes can create and edit documents and collaborate …",
  "description": "Samsung Notes can create and edit documents on mobile, table…",
  "score": 4.7744584,
  "rating_count": 15637801,
  "review_count": 107547,
  "price": 0,
  "currency": "USD",
  "category": "Productivity",
  "updated_at": "2025-09-23T06:45:47.000Z"
}
```
