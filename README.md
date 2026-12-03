# AI Customer Support Agent (n8n + Google Gemini)

An automated customer support system for an online store built with n8n, Google Gemini, and n8n Data Tables, paired with a lightweight web chat interface hosted on GitHub Pages.

## Live Demo
Try the live chat interface here: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/` *(replace with your GitHub Pages link)*

## How It Works

The project uses a main orchestrator workflow connected to four specialized sub-workflow tools that the AI agent calls depending on the customer's request:

- **`My workflow.json`**: The main entry point. It receives incoming messages via a POST webhook, validates that the message is not empty, passes the context to the Gemini AI Agent, logs the conversation to `Chat_History`, and sends back the final response.
- **`Order Lookup Workflow.json`**: Queries the `Orders` table by `order_id` and returns the current delivery status, order date, and total amount.
- **`Refund Checker Workflow.json`**: Checks whether an order is eligible for a refund by verifying that the order exists, hasn't already been refunded, and was placed within the 30-day return window.
- **`Create Support Ticket.json`**: Generates a unique ticket ID (`TKT-XXXX`) and logs standard product or shipping issues into the `Tickets` table.
- **`Human Escalation.json`**: Flags urgent cases or frustrated customers by creating a high-priority escalation ticket (`ESC-XXXX`) in the `Tickets` table.
- **`index.html`**: A simple HTML/CSS/JavaScript chat widget that sends customer messages to the n8n production webhook and displays replies in real time.

## Database Structure

To run this project in your own n8n workspace, create the following three Data Tables:

1. **`Orders`**: `order_id` (String), `customer_name` (String), `status` (String), `order_date` (String), `total` (Number)
2. **`Tickets`**: `ticket_id` (String), `customer_name` (String), `issue` (String), `priority` (String), `status` (String)
3. **`Chat_History`**: `customer_name` (String), `order_id` (String), `customer_message` (String), `ai_reply` (String)

## Setup Instructions

1. Import all five `.json` workflow files into n8n.
2. Create the three Data Tables listed above and connect them to the Data Table nodes in each workflow.
3. Add your Google Gemini API credential to the Chat Model node.
4. Publish the four sub-workflows first, then publish the main workflow (`My workflow`).
5. Copy your production webhook URL from the main workflow and paste it into `WEBHOOK_URL` inside `index.html`.
