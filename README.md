# E-commerce Scraper API

[English](#english) · [中文](#中文)

## English

Read public data from 8 platforms with Python or curl. Each platform has its own folder that runs on its own. You need one EveryInfra API key and no platform account or cookie.

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [Amazon](amazon/) | Search products by keyword, read product details and customer reviews, and get a category's best sellers list | $1.39 to $2.24 | [17](https://everyinfra.com/en/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_en_table) |
| [Walmart](walmart/) | Search Walmart.com products by keyword and read a product's details, customer reviews, and a marketplace seller's listings | $0.56 to $1.39 | [11](https://everyinfra.com/en/walmart-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=walmart_en_table) |
| [eBay](ebay/) | Search live listings and sold listings by keyword, and read a listing's details | $0.96 to $1.39 | [5](https://everyinfra.com/en/ebay-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=ebay_en_table) |
| [Etsy](etsy/) | Search Etsy listings by keyword and read a listing's details and a shop's profile | $1.39 | [5](https://everyinfra.com/en/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_en_table) |
| [Shopee](shopee/) | Search products by keyword, read product details, and list a shop's products | $1.39 to $6.40 | [10](https://everyinfra.com/en/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_en_table) |
| [AliExpress](aliexpress/) | Search products by keyword and read a product's details, variants, reviews and rating summary | $1.39 | [7](https://everyinfra.com/en/aliexpress-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=aliexpress_en_table) |
| [Google Play](google-play/) | Search apps by keyword and read an app's details and user reviews | $1.39 | [9](https://everyinfra.com/en/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_en_table) |
| [App Store](app-store/) | Search apps by keyword and read an app's details and user reviews | $1.39 | [7](https://everyinfra.com/en/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_en_table) |

The last column is the number of live endpoints for that platform, 71 in total.

### Quick start

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/amazon
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "camping tent"
```

For another platform, go to its folder. The commands are in that folder's README. Create the API key in the console: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=en_quickstart#quickstart>

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=en_mcp>

### Price

Billing is per call, with no monthly fee. Failed calls are not charged. A few endpoints count "this item does not exist" as one call, and the platform's README says so. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=en_pricing>

Follow applicable law and each platform's terms when you use the data. When you use personal information such as nicknames and avatars, keep only the fields you need.

## 中文

8 个平台的公开数据，用 Python 或 curl 读。每个平台一个目录，能单独运行。只需一把 EveryInfra API Key，不用平台账号和 Cookie。

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [Amazon](amazon/) | 按关键词搜商品，读商品详情和买家评价，看类目畅销榜 | $1.39 到 $2.24 | [17](https://everyinfra.com/amazon-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=amazon_zh_table) |
| [Walmart](walmart/) | 按关键词搜美国站商品，读商品详情、买家评价和第三方卖家的在售商品 | $0.56 到 $1.39 | [11](https://everyinfra.com/walmart-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=walmart_zh_table) |
| [eBay](ebay/) | 按关键词搜在售商品和已售记录，读商品详情 | $0.96 到 $1.39 | [5](https://everyinfra.com/ebay-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=ebay_zh_table) |
| [Etsy](etsy/) | 按关键词搜商品，读商品详情和店铺资料 | $1.39 | [5](https://everyinfra.com/etsy-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=etsy_zh_table) |
| [Shopee](shopee/) | 按关键词搜商品，读商品详情，看店铺里的商品 | $1.39 到 $6.40 | [10](https://everyinfra.com/shopee-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=shopee_zh_table) |
| [AliExpress](aliexpress/) | 按关键词搜商品，读商品详情、规格变体、评价和评分汇总 | $1.39 | [7](https://everyinfra.com/aliexpress-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=aliexpress_zh_table) |
| [Google Play](google-play/) | 按关键词搜应用，读应用详情和用户评价 | $1.39 | [9](https://everyinfra.com/google-play-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=google_play_zh_table) |
| [App Store](app-store/) | 按关键词搜应用，读应用详情和用户评价 | $1.39 | [7](https://everyinfra.com/app-store-api?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=app_store_zh_table) |

「全部接口」一列是这个平台在线上一共有多少个接口，这 8 个平台合计 71 个。

### 快速开始

```bash
git clone https://github.com/everyinfra/ecommerce-scraper-api.git
cd ecommerce-scraper-api/amazon
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "camping tent"
```

换平台就进另一个目录，命令写在那个目录的 README 里。API Key 在控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=zh_quickstart#quickstart>

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=zh_mcp>

### 怎么收费

按调用次数计费，没有月费。失败的调用不收费。个别接口查到「内容不存在」也算一次调用，写在那个平台的 README 里。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=ecommerce-scraper-api&utm_content=zh_pricing>

用数据时请遵守所在地法律和平台条款，用到昵称、头像等个人信息时只留业务用得上的字段。

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->

## License

MIT
