# Sales-Performance-Dashboard
# Sales Performance Dashboard

**Author:** Sibi Allen A

## Overview

A single-page interactive Power BI dashboard that tracks sales performance from 7 November 2022 to 29 December 2022. It was built with Power BI, using Claude through an MCP (Model Context Protocol) server in VS Code for AI assistance.

**Objective:** show total performance at a glance and compare sales across products, cities, managers, purchase types, payment methods and dates.

## Dashboard preview

![Sales Performance Dashboard](sales_dashboard.png)

## Connecting Claude to Power BI using MCP (VS Code)

These steps use Claude Desktop with Microsoft’s local Power BI Modeling MCP Server, installed through VS Code. The server works on the data model (tables, measures, relationships).

### Prerequisites

- Windows PC with Power BI Desktop
- Visual Studio Code
- Claude Desktop, signed in

### Steps

1. In VS Code, open Extensions (Ctrl+Shift+X), search for **Power BI Modeling MCP Server** (publisher: analysis-services) and install it.
2. In File Explorer, open `%USERPROFILE%\.vscode\extensions` and find the folder starting with `analysis-services.powerbi-modeling-mcp`.
3. Inside its `server` folder, copy the full path of `powerbi-modeling-mcp.exe`.
4. In Claude Desktop, open **Settings > Developer > Edit Config**. Add the server to `claude_desktop_config.json` as shown below, using your own path and keeping your existing settings.

```json
{
  "mcpServers": {
    "powerbi-authoring-local": {
      "command": "C:\\Users\\<your-username>\\.vscode\\extensions\\analysis-services.powerbi-modeling-mcp-1.0.2-win32-x64\\server\\powerbi-modeling-mcp.exe",
      "args": ["--start", "--accept-eula"]
    }
  }
}
```

5. Save the file, quit Claude Desktop completely (including from the system tray) and reopen it. Check that `powerbi-authoring-local` appears under **Settings > Developer**.
6. Open your report (.pbix) in Power BI Desktop and keep it open.
7. Start a new chat and type: *Connect to the Power BI Desktop model that is open and list its tables.*
8. Approve the tool requests, then ask for changes, for example: *Create an Average Order Value measure.*
9. Check each change in Power BI Desktop and save the file.

**Tips:** back up the .pbix before making changes. After an extension update, the folder name changes, so register the new path.

References: [Power BI Modeling MCP Server](https://github.com/microsoft/powerbi-modeling-mcp) and a [Claude setup walkthrough](https://beyondtheanalytics.com/blog/claude-ai-power-bi-mcp-setup-guide).

## Data fields

The dashboard uses these fields:

| Field | Use |
| --- | --- |
| Date | Date slicer and sales trend |
| Product | Product chart and slicer |
| City | City chart and slicer |
| Manager | Manager chart |
| Purchase Type | Donut chart and slicer |
| Payment Method | Donut chart |
| Sales and quantity values | KPI cards and all charts |

## Measures

| Measure | Meaning | Value (all data) |
| --- | --- | --- |
| Total Sales | Sum of sales value | 7,69,516 |
| Total Orders | Number of orders | 254 |
| Total Quantity Sold | Sum of units | 1,16,995 |
| Average Order Value | Total Sales ÷ Total Orders | 3,029.59 |

Typical DAX for the average is shown below.

```
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

## Visuals and build steps

| Visual | Type | Fields |
| --- | --- | --- |
| Four KPI cards | Card | One measure each |
| Sales by Product | Bar chart | Product, Total Sales |
| Sales by City | Column chart | City, Total Sales |
| Sales Trend by Date | Line chart | Date, Total Sales |
| Sales by Purchase Type | Donut chart | Purchase Type, Total Sales |
| Sales by Payment Method | Donut chart | Payment Method, Total Sales |
| Sales by Manager | Bar chart | Manager, Total Sales |
| Filters | Slicers | Date range, City, Product, Purchase Type |

1. Load the data into Power BI and check each column’s data type.
2. Create the four measures.
3. Add the KPI cards across the top and the slicers below them.
4. Add the six charts in two rows of three.
5. Apply the dark blue theme, titles and alignment.

## Key insights

- **Products:** Burgers contribute about half of total sales, far ahead of Fries and Chicken Sandwiches.
- **Cities:** Lisbon leads, followed by London, Madrid, Berlin and Paris.
- **Purchase type:** Online 39.66%, In-store 37.13%, Drive-thru 23.21%.
- **Payment method:** Credit Card 47.01%, Cash 31.08%, Gift Card 21.91%.
- **Managers:** Joao Silva records the highest sales, followed by Tom Jackson.
- **Trend:** a sharp peak around 13 November, short dips around 20 November and early December, then a gradual rise.
