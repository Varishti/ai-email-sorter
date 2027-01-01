# AI Email Sorter

An n8n workflow that reads new Gmail messages, uses Google Gemini
to sort them, and adds a matching label.

## How it works
1. Gmail Trigger checks for new unread emails every minute
2. Text Classifier asks Gemini which category fits
3. Gmail adds one label: AI-Bills, AI-Important, AI-Jobs or AI-Promotions
4. Unclear emails are left without a label

## Set it up
1. Import the JSON file into n8n
2. Add your own Gmail and Gemini credentials
3. Create the four labels in Gmail
4. Choose the matching label in each Gmail box, then publish

## Results
Tested with ___ emails, ___ labelled correctly.

## Limits
- Reads only the sender, subject and a short preview
- Runs only while n8n is running
- Only adds labels. It never deletes or replies

Built with n8n, Docker, the Gmail API and Google Gemini,
following a guided build with AI help.
