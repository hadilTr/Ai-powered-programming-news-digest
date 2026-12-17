# AI-Powered Programming News Digest with n8n & Groq

An automated workflow that collects technology articles from Hacker News, uses Groq AI to identify programming-related content, and sends a daily email digest.

## Overview

This project automates the collection and filtering of programming-related news using n8n and a Large Language Model (LLM).

The workflow runs daily, retrieves articles from Hacker News RSS, classifies article titles using Groq AI, and sends selected articles by email.

## Workflow Architecture

![Workflow Overview](screenshots/workflow-overview.png)

### Workflow Steps

1. **Schedule Trigger:** Starts the workflow daily at 6:00 AM.
2. **RSS Feed Read:** Retrieves articles from Hacker News.
3. **Limit:** Selects the first 10 articles.
4. **Groq LLM Classification:** Determines whether each article is related to programming.
5. **Merge:** Combines the classification results with the original article data.
6. **Filter:** Keeps only articles classified as programming-related.
7. **Python Code:** Generates HTML links for the selected articles.
8. **Send Email:** Sends the daily digest using SMTP.

## Technologies Used

- **n8n** – Workflow automation and orchestration.
- **Groq API** – LLM-based article classification.
- **Hacker News RSS** – News source.
- **Python** – HTML email content generation.
- **SMTP** – Email delivery.

## Example Output

![Email Preview](screenshots/email-preview.png)

## Installation & Configuration

1. Clone this repository:

   ```bash
   git clone https://github.com/hadilTr/Ai-powered-programming-news-digest.git
   ```

2. Open your n8n instance.
3. Import the JSON workflow from `workflow/programming-news-digest.json`.
4. Configure your Groq API credentials.
5. Configure your SMTP email credentials.
6. Set your recipient email address.
7. Test the workflow and activate it.

## Future Improvements

- Generate AI summaries for selected articles.
- Categorize articles by technology.
- Add article relevance scoring.
- Improve the HTML email template.
- Prevent duplicate articles across daily digests.

## Project Status

Version 1 – Implemented: automated RSS collection, LLM-based classification, filtering, and email delivery.
