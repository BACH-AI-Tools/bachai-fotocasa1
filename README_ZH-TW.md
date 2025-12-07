# Fotocasa1 MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Fotocasa1 API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-fotocasa1`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Fotocasa1 API。

- **PyPI 套件名**: `bach-fotocasa1`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-fotocasa1
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-fotocasa1 bach_fotocasa1

# 或指定版本
uvx --from bach-fotocasa1@latest bach_fotocasa1
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-fotocasa1

# 运行（命令名使用下划线）
bach_fotocasa1
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-fotocasa1": {
      "command": "uvx",
      "args": ["--from", "bach-fotocasa1", "bach_fotocasa1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-fotocasa1": {
      "command": "uvx",
      "args": ["--from", "bach-fotocasa1", "bach_fotocasa1"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `property_details`

Get property details. Requires the property ID.

**端点**: `GET /propertydetails`


**参数**:

- `id` (string) *必需*: Property Id. 'Id' tag from properties listing. It should have this format: '1_123456789'. NOT to be confused with the 'propertyId', which doesn't include the first number. The first number indicates the operation. 1 is for sale, 3 is for rent.



---


### `list_properties`

List Properties. Requires locationId, lat and lon which can be obtained through autocomplete endpoint. Pick the property type value to extract Homes, Premises, Garages, Offices, Box Rooms, Lands or Buildings.

**端点**: `GET /listproperties`


**参数**:

- `locationId` (string) *必需*: Also known as combinedLocationIds. Get this value from suggested locations (autocomplete endpoint). All Spain ID: 724,0,0,0,0,0,0,0,0

- `propertyType` (string) *必需*: Property Type to search. Default value is Homes.

- `operation` (string) *必需*: Example value: 

- `pageNumber` (number) *必需*: Example value: 1

- `latitude` (string) *必需*: Example value: 40.4096

- `longitude` (string) *必需*: Example value: -3.68624

- `sorting` (string) *必需*: Pick between: Fotocasa Rating: scoring (default) Latest: publicationDate Cheapest: price Most expensive:

- `onlyCount` (string): Example value: 

- `isNewConstruction` (string): Example value: 

- `minPrice` (number): Example value: 

- `maxPrice` (number): Example value: 

- `minRooms` (number): Minimum number of rooms. Pick between: 1, 2, 3 or 4. Anything above will be ignored.

- `minBathrooms` (number): Minimum number of bathrooms. Pick between: 1, 2 and 3. Anything above will be ignored.

- `allFlats` (string): Example value: 

- `intermediateFloors` (string): Example value: 

- `apartment` (string): Example value: 

- `penthouse` (string): Example value: 

- `duplexApartment` (string): Example value: 

- `loftType` (string): Example value: 

- `groundFloor` (string): Example value: 

- `studioType` (string): Example value: 

- `allHouses` (string): Example value: 

- `houseOrChalet` (string): Example value: 

- `ruralProperty` (string): Example value: 

- `semiDetached` (string): Example value: 



---


### `get_suggestions`

Get location suggestions (autocomplete)

**端点**: `GET /getsuggestions`


**参数**:

- `query` (string) *必需*: Example value: madrid



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
