# Restaurant Lead Enrichment Automation

An automated **local-business lead enrichment pipeline** built with **n8n, Serper API, JavaScript, Regex, website extraction, and Google Sheets**.

The workflow automates repetitive research for local restaurants by taking basic business information and enriching it with publicly discoverable contact and social-media data.

## Overview

Manual lead generation often requires searching for each restaurant individually, opening websites, finding contact pages, locating Instagram profiles, and manually copying information into a spreadsheet.

This workflow converts that process into an automated data-enrichment pipeline.

**Input:** Restaurant name + location

**Output:** Enriched business profile containing contact, website, Instagram, and publicly indexed Instagram statistics.

```text
Google Sheets
     │
     ▼
Input Validation
     │
     ▼
Batch Processing
     │
     ├──────────────► Serper Maps Search
     │                       │
     │                       ▼
     │                Business Details
     │
     ├──────────────► Instagram Search
     │                       │
     │                       ▼
     │                Profile Discovery
     │
     └──────────────► Website Extraction
                             │
                             ▼
                      Contact Page Detection
                             │
                             ▼
                      Email Extraction
                             │
                             ▼
                    Data Cleaning & Compilation
                             │
                             ▼
                    Instagram Statistics Search
                             │
                             ▼
                    Google Sheets Update
```

## Features

* Automated local-business discovery
* Google Maps data enrichment through Serper
* Instagram profile discovery through search
* Custom JavaScript-based data processing
* Regex-based email extraction
* Automatic contact/about page detection
* Instagram URL filtering and normalization
* Extraction of publicly indexed follower, following, and post counts
* Batch processing to control request flow
* Error-tolerant HTTP requests
* Automatic synchronization with Google Sheets

## Input

The workflow expects a Google Sheet containing at least:

| Column      | Required | Description                        |
| ----------- | -------- | ---------------------------------- |
| `Name`      | Yes      | Restaurant/business name           |
| `Location`  | Yes      | City, locality, or search location |
| `Instagram` | No       | Existing Instagram value           |
| `Email`     | No       | Existing email value               |

Example:

```csv
Name,Location,Instagram,Email
Example Restaurant,Mumbai,NA,NA
Another Restaurant,Pune,NA,NA
```

## Output

The workflow attempts to populate:

| Field       | Description                       |
| ----------- | --------------------------------- |
| `Name`      | Business name                     |
| `Location`  | Business address/location         |
| `Phone`     | Publicly available business phone |
| `Website`   | Business website                  |
| `Instagram` | Discovered Instagram profile      |
| `Email`     | Extracted business email          |
| `Followers` | Indexed Instagram follower count  |
| `Following` | Indexed Instagram following count |
| `Posts`     | Indexed Instagram post count      |

If information cannot be extracted, the workflow uses `NA`.

## How It Works

### 1. Google Sheets Trigger

The workflow starts when the input Google Sheet provides a lead.

The sheet acts as the initial data source as well as the final destination for enriched results.

### 2. Input Filtering

The workflow checks whether a valid business name exists and whether enrichment fields require processing.

This prevents unnecessary processing of incomplete or already-enriched records.

### 3. Batch Processing

Leads are processed individually using n8n batch processing.

This provides better control over external API requests and reduces uncontrolled request bursts.

### 4. Business Data Discovery

The workflow sends the restaurant name and location to the Serper Maps endpoint.

It attempts to retrieve:

* Address
* Phone number
* Website

### 5. Instagram Profile Discovery

A separate search is performed using the restaurant name and `instagram`.

The custom JavaScript extraction logic evaluates returned URLs and rejects common Instagram content pages such as:

```text
/p/
/reel/
/reels/
/explore/
/tags/
/locations/
```

Tracking parameters are removed from valid URLs.

The workflow then favors the shortest matching Instagram profile URL as a heuristic for identifying the actual profile.

### 6. Website Extraction

Once a business website is discovered, the workflow requests the website HTML.

A custom Code node searches the HTML for likely:

```text
contact
about
get-in-touch
```

pages.

Relative URLs are converted into complete URLs before the contact page is requested.

### 7. Email Extraction

The website and detected contact page are combined and processed using a JavaScript Regex pattern.

The workflow:

* Extracts email-like strings
* Converts them to lowercase
* Removes duplicates
* Filters common image-file false positives
* Ignores obvious example addresses

The first valid email is returned.

### 8. Instagram Statistics

If an Instagram profile is found, the workflow performs an additional search for that profile.

The returned search snippet is parsed using Regex to identify:

```text
Followers
Following
Posts
```

These values are based on publicly indexed search information and should therefore be treated as potentially stale.

### 9. Data Compilation

All extracted information is combined into a normalized record:

```text
Name
Location
Phone
Website
Instagram
Email
Followers
Following
Posts
```

### 10. Google Sheets Synchronization

The final record is written back to the Google Sheet.

The business `Name` is used as the matching column for the update operation.

## Technologies Used

* **n8n** — workflow orchestration
* **Serper API** — Google Search and Maps data retrieval
* **JavaScript** — custom extraction and transformation logic
* **Regex** — email and social-statistic extraction
* **HTTP Requests** — website and API communication
* **Google Sheets** — input/output data store

## Setup

### Prerequisites

You will need:

1. An n8n instance
2. A Google account with Google Sheets access
3. A Serper API key
4. A Google Sheet containing your leads

### 1. Import the Workflow

Import:

```text
restaurant_lead_enrichment_n8n_sanitized.json
```

into n8n.

### 2. Configure Google Sheets

Connect your own Google Sheets credentials and select your spreadsheet.

Create columns similar to:

```text
Name
Location
Instagram
Email
Phone
Website
Followers
Following
Posts
```

At minimum, `Name` and `Location` should contain data.

### 3. Configure Serper

The workflow requires a Serper API key for its search requests.

The GitHub version does **not** contain a real API key.

The workflow references:

```text
{{ $env.SERPER_API_KEY }}
```

Configure this variable securely in your n8n environment, or replace the authentication mechanism with an appropriate n8n credential.

**Never commit an API key directly into the workflow or repository.**

## Security

The repository version has been sanitized to avoid exposing:

* API keys
* Private Google Sheet identifiers
* Personal account information
* n8n instance identifiers
* Authentication tokens

For production deployments, use n8n credentials or environment variables for secrets.

Recommended `.gitignore`:

```gitignore
.env
*.env
credentials.json
secrets.json
.n8n/
```

## Limitations

This workflow relies on external search engines and publicly accessible websites, so results are not guaranteed.

### Search Accuracy

Businesses with similar names may produce incorrect search results.

Location should therefore be provided as accurately as possible.

### Instagram Statistics

Follower, following, and post counts are extracted from search-engine indexed information rather than Instagram's internal API.

The values may be:

* Missing
* Delayed
* Approximate
* Outdated

### Website Extraction

Some websites may block automated requests, require JavaScript rendering, or hide email addresses behind forms.

These cases may result in missing fields.

### Rate Limits

External APIs have request limits.

Batch processing helps control request volume, but large-scale usage should still implement appropriate rate-limit handling and monitoring.

## Responsible Use

This project is intended for legitimate business research and automation.

Before deploying it at scale:

* Review the terms of service of the APIs and websites being accessed.
* Respect website `robots.txt` and applicable restrictions.
* Follow applicable privacy and data-protection regulations.
* Avoid collecting information that you are not authorized to process.
* Validate important information before using it for business decisions or outreach.

## Project Structure

```text
restaurant-lead-enrichment/
│
├── README.md
├── restaurant_lead_enrichment_n8n_sanitized.json
└──13NodeArchitecture.png
```

## What This Project Demonstrates

This project demonstrates practical experience with:

* Workflow automation
* API integration
* REST APIs
* Data enrichment
* Web data extraction
* JavaScript scripting
* Regex-based parsing
* Data normalization
* Batch processing
* Error handling
* API rate-limit management
* Google Sheets integration
* Multi-step workflow orchestration

Rather than manually researching each business, the system converts the process into a repeatable automated pipeline.

## Future Improvements

Potential extensions include:

* Better business/entity matching
* Confidence scoring for extracted information
* Multiple-email extraction
* More robust website crawling
* Retry and exponential backoff strategies
* Structured logging
* Deduplication based on business identity
* Additional social platforms
* CRM integration
* Lead-quality scoring
* Automated outreach qualification

## Disclaimer

This project is provided as an automation example.

Search results and extracted information should be independently validated before being used for business decisions, sales outreach, or other consequential activities.
