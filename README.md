# LeetCode Tracker (n8n)

## Overview
This project is a simple automation workflow built using n8n to log solved LeetCode problems into a Google Sheet.

## How it works
- A form is used to submit problem details
- n8n receives the form data
- The data is appended as a new row in Google Sheets

Flow:
Form → n8n → Google Sheets

## Data captured
- problem_title
- difficulty
- language
- solution_link
- date_solved (auto-generated)

## Tech used
- n8n
- Google Sheets API
- OAuth2

