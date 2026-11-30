
# Scout AI Agent - Installation & Setup Guide

## Overview

This guide documents how to recreate Scout, an AI-powered business research agent built using n8n.

## Prerequisites

- Windows 11 or another supported operating system
- Node.js and npm
- Internet connection
- Google account
- Google Gemini API credentials
- Tavily API credentials

## Step 1: Install n8n

Open Command Prompt and run:

    npm install -g n8n

Start n8n:

    n8n

Open your browser and navigate to:

    http://localhost:5678

## Step 2: Import the Workflow

1. Download scout-workflow.json from this repository.
2. Open n8n.
3. Create a new workflow.
4. Import the downloaded JSON file.
5. Save the workflow.

## Step 3: Configure Google Gemini

1. Obtain an API key from Google AI Studio.
2. Open the Google Gemini Chat Model node.
3. Create a new credential.
4. Enter your API key.
5. Select an available Gemini model.
6. Save the configuration.

## Step 4: Configure Tavily

1. Create a Tavily account.
2. Obtain an API key.
3. Install the Tavily community node if required.
4. Open the Tavily search node.
5. Configure your API credentials.

## Step 5: Configure Google Sheets

1. Create a Google spreadsheet.
2. Add the following column headers:
   - Date
   - Research Results
3. Configure Google OAuth 2.0 authentication.
4. Connect your Google Sheets credentials in n8n.
5. Select your spreadsheet and worksheet.
6. Verify the column mappings.

## Step 6: Configure Scout

Scout's research instructions are included in the exported workflow.

Review and customize the instructions based on your business goals, budget, and research requirements.

## Step 7: Test the Workflow

1. Execute the workflow manually.
2. Verify that the Gemini model responds.
3. Confirm that Tavily performs a web search.
4. Check Google Sheets for the generated report.
5. Review the results for accuracy.

## Step 8: Schedule Automation

The workflow is configured to run daily at 8:00 AM.

Verify your workflow timezone before publishing or activating it.

For local installations, the computer and n8n server must remain running for scheduled execution.

## Security Considerations

- Never publish API keys or passwords.
- Store credentials securely within n8n.
- Remove private identifiers before exporting workflows.
- Disable MCP access when it is not required.
- Review exported JSON before uploading it publicly.

## Current Limitations

- Local hosting requires the computer to remain running.
- AI-generated research requires human verification.
- API usage limits may apply.
- Scheduled execution requires further testing.
- The sanitized workflow requires new credentials.

## Documentation Status

This guide is based on my initial Scout configuration.
Reinstallation from the public JSON has not yet been tested.
