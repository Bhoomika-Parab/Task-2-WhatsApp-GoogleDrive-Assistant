# Task 2 - WhatsApp + Google Drive Assistant (n8n Workflow)

Hi!  
This is my submission for **Task 2** of the internship challenge. The goal was to create an automation workflow using **n8n** that connects **WhatsApp** (via Twilio) with **Google Drive** so users can send commands and get results through chat.

---

## What It Does

If someone sends a WhatsApp message like: LIST /ProjectX

This workflow:

1. Receives the message using a Webhook.
2. Parses the command and extracts the folder name.
3. Searches for that folder in Google Drive.
4. Lists all the files inside it.
5. Sends back a WhatsApp reply with the file names.

---

## Tools I Used

- **n8n** (workflow builder)
- **Twilio Sandbox for WhatsApp**
- **Google Drive API**
- Basic JavaScript expressions inside n8n

---

## Example Output (on WhatsApp)

Internship Task.pdf  
requirements.txt  

---

## Files I'm Submitting

| File Name                               | What it Contains                        |
|----------------------------------------|-----------------------------------------|
| `Task2_WhatsApp_GDrive_Workflow.json`  | My actual n8n workflow (exported)       |
| `WhatsApp_Response_Screenshot.png`     | Screenshot showing it working on WhatsApp |
| `README.md`                            | This file you're reading now           |

---

## A Note from Me

This was my first time using **n8n** in an real-world project, and I really enjoyed figuring out how to connect everything. I found it especially interesting to parse the WhatsApp message and make dynamic replies work. It helped me see how useful automation tools can be when combined with APIs.

Thanks for reading and for the chance to work on this!

– **Bhoomika Parab**