# ICP Filtering and Salesforce Lookup

## Overview

This workflow takes a list of conference exhibitors from a Google Sheet, enriches each company with a website domain and description (using AI when data is missing), checks Salesforce for any existing account or lead records, and then uses an AI agent to classify each company as "Include" or "Exclude" based on your Ideal Customer Profile. The results - complete with priority scores, reasoning, and Salesforce interaction summaries - are written back to the sheet and sorted into separate Include and Exclude tabs. It turns a raw exhibitor list into a prioritized, sales-ready target list without manual research.

## How It Works

```
Google Sheets (read exhibitors) -> Filter already processed -> Clean data -> Extract domain -> Loop in batches of 5 -> Check if website exists -> AI finds missing domains/descriptions -> Merge enriched data -> Salesforce sub-workflow lookup -> Branch on record status -> Merge Salesforce results -> AI ICP Filtering Agent (Include/Exclude + Priority A/B/C) -> Update source sheet status -> Route to Include or Exclude sheet
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Google Sheets\nRead Exhibitors"] --> B["Filter\nSkip Already Processed"]
    B --> C["Clean and\nNormalize Data"]
    C --> D["Extract Domain\nfrom Website URL"]
    D --> E["Loop Over Items\nBatch of 5"]
    E --> F{"Website URL\nExists?"}
    F -- Yes --> G{"Description\nAvailable?"}
    F -- No --> H["AI Agent\nFind Domain + Description"]
    G -- Yes --> I["Set Details\nAs-Is"]
    G -- No --> J["AI Agent\nGenerate Description"]
    H --> K["Merge All\nEnriched Records"]
    I --> K
    J --> K
    K --> L["Salesforce\nSub-Workflow Lookup"]
    L --> M{"Record\nFound?"}
    M -- No Record --> N["Set: No Record Found"]
    M -- Found + Summary --> O["Set: Record + Summary"]
    M -- Found, No Summary --> P["Set: Record, No Summary"]
    N --> Q["Merge Salesforce\nResults"]
    O --> Q
    P --> Q
    Q --> R["AI ICP Filtering Agent\nInclude/Exclude + Priority"]
    R --> S["Update Source Sheet\nMark as Done"]
    S --> T{"Include or\nExclude?"}
    T -- Include --> U["Include Sheet\nUpdate"]
    T -- Exclude --> V["Exclude Sheet\nUpdate"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style E fill:#3D5A80,color:#fff
    style H fill:#4A6D7C,color:#fff
    style J fill:#4A6D7C,color:#fff
    style L fill:#2C5F7C,color:#fff
    style R fill:#3D5A80,color:#fff
    style U fill:#274C36,color:#fff
    style V fill:#4A5568,color:#fff
```

### Workflow Steps

1. **Read Exhibitors** - Pulls all rows from the Google Sheet exhibitors tab.
2. **Filter Processed** - Skips any rows already marked as "done."
3. **Clean Data** - Normalizes fields and fills defaults (e.g., "not available" for missing values).
4. **Extract Domain** - Parses the company website URL to extract a clean domain name.
5. **Batch Processing** - Loops through records in batches of 5 to manage API rate limits.
6. **Domain/Description Enrichment** - If the website URL is missing, an AI agent (GPT-4o-mini) researches the company name to find the official domain and writes a short description. If the URL exists but the description is missing, a separate AI agent generates one.
7. **Salesforce Lookup** - Calls a sub-workflow that searches Salesforce for matching Accounts and Leads by domain. If found, it fetches tasks, events, and notes, then summarizes the interaction history using AI.
8. **ICP Filtering** - An AI agent (GPT-4.1-mini) classifies each company as Include or Exclude based on detailed ICP criteria (SaaS platforms, POS systems, review/reputation tools, etc.) and assigns a priority: A (high), B (medium), or C (low).
9. **Write Results** - Updates the source sheet row as "done" and routes the company to either the Include or Exclude tab with all enrichment data.

## Integrations

- **Google Sheets** - Source exhibitor list and output Include/Exclude sheets
- **OpenAI (GPT-4o-mini / GPT-4.1-mini)** - Domain lookup, company description generation, interaction summarization, and ICP classification
- **Salesforce** - Account and Lead lookup, task/event/note retrieval

## Setup

1. Import `ICP_Filtering_and_Salesforce_Lookup.json` into your n8n instance.
2. Configure credentials for Google Sheets, OpenAI, and Salesforce.
3. Update the Google Sheet document ID and sheet names to match your exhibitor spreadsheet.
4. Ensure the Salesforce sub-workflow ("Salesforce Exhibitors Integration") is imported and accessible.
5. Customize the ICP filtering prompt in the AI agent node if your target criteria differ.
6. Activate the workflow and trigger via the form or manual execution.
