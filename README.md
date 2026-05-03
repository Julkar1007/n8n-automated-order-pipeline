# Automated AI Order Management Pipeline

## Overview
This repository contains an enterprise-grade n8n workflow that automates the entire lifecycle of customer orders via Telegram. It utilizes an LLM agent for natural language order parsing, dynamically manages inventory in Google Sheets, and automates the generation and distribution of PDF delivery notes.

## Architecture & Data Flow

1. **Trigger:** Listens for incoming customer messages via Telegram Webhook.
2. **AI Agent Processing:** 
   - Routes messages to an OpenAI `gpt-4o-mini` agent.
   - The agent accesses a custom Google Sheets Tool to verify real-time inventory.
   - Strict prompt engineering ensures the agent calculates quantities without exposing backend pricing or stock levels.
3. **Order Confirmation & Routing:** An `If` node evaluates the AI's output for an "ORDER_CONFIRMED" flag.
4. **Parallel Execution (If Confirmed):**
   - **Path A (Document Generation):** Generates HTML delivery notes, pushes to Google Docs, exports as a PDF via Google Drive API, and forwards the document to a supplier Telegram channel.
   - **Path B (Inventory Sync):** Executes a custom JavaScript node to parse the order array, subtract quantities from current stock, and bulk-update the Google Sheets database.
   - **Path C (Customer Notification):** Dispatches a formatted confirmation receipt back to the customer's Telegram chat.

## Technical Stack
* **Orchestration:** n8n
* **LLM / AI:** OpenAI API (gpt-4o-mini), LangChain Memory Buffer
* **Database / Backend:** Google Sheets API
* **Document Processing:** Google Docs API, Google Drive API (HTML to PDF conversion)
* **Communication:** Telegram Bot API

## Setup Instructions

1. **Import Workflow:**
   - Copy the `workflow.json` file.
   - In your n8n instance, go to workflows -> Import from File -> Select `workflow.json`.
2. **Configure Credentials:**
   - Connect a valid Telegram Bot Token.
   - Authenticate Google Drive, Google Docs, and Google Sheets via OAuth2 or Service Account.
   - Input your OpenAI API Key.
3. **Database Schema:**
   - The workflow expects a Google Sheet with the following headers: `Item Name`, `Qty in Stock`, `Unit`. 
   - Update the Spreadsheet ID in the Google Sheets nodes to match your database.
4. **Folder Configuration:**
   - Update the `folderId` in the "Get Latest Delivery Note" and "Create Google Doc" nodes to target your specific Google Drive directory.