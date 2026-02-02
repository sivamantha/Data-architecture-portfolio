# On-Premise Data Architecture

## Overview
This document describes the on-premise data architecture designed to ingest, process, and serve data from various source systems to AI agents and analytics tools. The system utilizes a Docker-based runtime for data extraction and loading, transforms data into specialized data marts, and enables consumption through both AI interfaces and direct analytics access.

## Architecture Components

### 1. Source Systems
The architecture ingests data from four primary categories of operational systems:
*   **Core Banking**: Mission-critical banking and financial transaction data.
*   **CRM & Support**: Customer data from platforms like **Salesforce**, **Zendesk**, and **Dynamics 365**.
*   **Marketing & Ads**: Campaign and performance metrics from **Google Ads** and **Meta**.
*   **Transactional & ERP**: Enterprise resource planning and e-commerce data from systems like **NetSuite** and **Shopify**.

### 2. Data Ingestion Layer
*   **Docker Container Runtime Environment**: This central processing environment hosts the extraction and loading logic.
*   **Extract Data**: Connectors pull data from the configured source systems.
*   **Load Raw Data (Staging)**: Extracted data is loaded into a persistent staging area in its raw format.
*   **Trigger Sync Job**: An orchestration mechanism triggers periodic data synchronization to ensure freshness.

### 3. Data Transformation & Storage
*   **Enterprise Data Warehouse (EDW)**: Acts as the central repository for processed data.
*   **Execute SQL & Materialize Marts**: Raw data is transformed via SQL pipelines to create domain-specific **Data Marts**. These marts are optimized for analytical querying and reporting.

### 4. Consumption & Access Layer
The architecture enables data consumption through two distinct channels:

#### A. AI Agent Integration
*   **User Prompt / Tool Call**: An interface accepts user natural language prompts or programmatic tool calls.
*   **Read-Only SQL Query**: The AI agent performs read-only queries against the governed Data Marts to retrieve accurate context.
*   **AI Response (Data + Analysis)**: The system combines the retrieved data with LLM capabilities to return comprehensive answers and analysis to the user.

#### B. Direct Analytics Access
*   **Direct Access**: Data analysts and Business Intelligence (BI) tools are granted direct read access to the Data Marts for dashboarding, reporting, and deep-dive analysis.
