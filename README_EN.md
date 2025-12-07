# Fotocasa1 MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Fotocasa1 API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-fotocasa1`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Fotocasa1 API.

- **PyPI Package**: `bach-fotocasa1`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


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

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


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

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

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



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
