# 📅 BookFlow AI – Appointment Booking Automation

**BookFlow AI** is an AI-powered appointment booking automation workflow built with **n8n, Google Gemini, Google Calendar, Google Sheets, and REST APIs**.

The project demonstrates how AI and workflow automation can be combined to understand customer appointment requests, extract booking information, validate required details, check Google Calendar availability, create appointments, and manage conversation sessions.

---

## 🚀 Project Overview

Traditional appointment booking often requires manual communication, checking calendars, collecting customer information, and confirming appointments.

BookFlow AI automates these steps using an **AI-powered n8n workflow**.

A customer can send an appointment request through a webhook, and the workflow uses Google Gemini to understand the request and extract structured booking information.

The workflow can then:

* Receive appointment requests through a webhook
* Extract customer information using AI
* Understand appointment requests written in natural language
* Identify requested service, date, and time
* Validate required booking information
* Check Google Calendar availability
* Create a Google Calendar event when the requested slot is available
* Return an appointment confirmation
* Inform the customer when a requested slot is unavailable
* Store incomplete booking sessions in Google Sheets when service information is missing

---

## 🧠 Workflow Architecture

```text
Customer Request
       ↓
    Webhook
       ↓
   Edit Fields
       ↓
   Google Gemini
       ↓
Parse Appointment Data
       ↓
   Check Service
       ↓
 ┌─────┴──────────────┐
 │                    │
Service Missing    Service Provided
 │                    │
 ↓                    ↓
Create Session    Prepare Booking Data
 │                    ↓
 ↓              Validate Request
Google Sheets         ↓
 │              Required Information?
 ↓                 ↓         ↓
Ask for Service   Yes       No
                  ↓          ↓
          Check Calendar   Stop / Missing Data
                  ↓
          Check Availability
                  ↓
             Slot Available?
              ↓          ↓
            Yes          No
             ↓            ↓
      Create Event    Slot Not Available
             ↓
      Booking Confirmation
```

---

# ✨ Key Features

## 🤖 AI-Powered Appointment Understanding

Google Gemini is used through the n8n AI Agent to understand customer requests written in natural language.

For example, a customer can send:

```text
Hi, I want to book a consultation tomorrow at 3 PM.
My name is John Doe.
```

The AI extracts structured information such as:

```json
{
  "intent": "book_appointment",
  "customer_name": "John Doe",
  "email": "",
  "phone": "",
  "service": "Consultation",
  "date": "2026-08-19",
  "time": "15:00",
  "missing_information": ["email", "phone"]
}
```

The AI is responsible only for understanding and structuring the request.

Actual calendar availability checking and appointment creation are handled by n8n.

---

# 📥 Webhook Input

The workflow starts with an **HTTP POST Webhook**.

### Webhook Path

```text
POST /webhook/bookflow-appointment
```

The webhook receives customer information and their appointment request.

### Example Request

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "01712345678",
  "message": "I want to book a consultation on August 20, 2026 at 3 PM."
}
```

---

# 🧩 Workflow Components

## 1. Webhook

The **Webhook** node is the entry point of the workflow.

It accepts customer appointment requests using an HTTP POST request.

---

## 2. Edit Fields

The **Edit Fields** node extracts the required information from the incoming webhook request.

The workflow extracts:

* Name
* Email
* Phone
* Customer message
* Request timestamp

Example:

```text
name
email
phone
message
request_received_at
```

---

## 3. Google Gemini AI Agent

The **AI Agent** uses Google Gemini to understand the customer's message.

The AI is instructed to:

* Extract customer name
* Extract email
* Extract phone
* Identify service
* Identify appointment date
* Identify appointment time
* Identify customer intent
* Identify missing information

### Supported Intent Types

```text
book_appointment
cancel_appointment
reschedule_appointment
unknown
```

The AI also follows date interpretation rules for expressions such as:

```text
today
tomorrow
next Monday
this Friday
tomorrow morning
```

Dates are returned in:

```text
YYYY-MM-DD
```

and times are returned in:

```text
HH:mm
```

---

# 4. Parse Appointment Data

The **Parse Appointment Data** Code node converts the AI Agent's JSON output into structured n8n data.

This allows the remaining workflow nodes to work with individual booking fields.

---

# 5. Check Service

The workflow checks whether the customer has provided a service.

### If service is missing

The workflow:

```text
Create Session
      ↓
Google Sheets
      ↓
Ask for Service
```

The customer receives a response asking what type of service they want to book.

Example:

```text
Hi John! Thanks for your request.
What type of service would you like to book?
```

### If service is provided

The workflow continues toward appointment validation and calendar availability checking.

---

# 6. Create Session

When service information is missing, the workflow creates a unique session ID.

Example:

```text
BF-1723950000000-x7k9p2
```

The session stores:

* Session ID
* Customer name
* Email
* Phone
* Service
* Date
* Time
* Status

The status is currently:

```text
waiting_for_service
```

---

# 📊 Google Sheets Integration

BookFlow AI uses **Google Sheets** to store incomplete conversation sessions.

The current workflow uses a Google Sheets document named:

```text
BookFlow AI – Appointment Database
```

and a sheet named:

```text
Conversation Sessions
```

### Stored Fields

```text
session_id
name
email
phone
service
date
time
status
```

### Example

| session_id | name     | email                                       | phone       | service | date       | time  | status              |
| ---------- | -------- | ------------------------------------------- | ----------- | ------- | ---------- | ----- | ------------------- |
| BF-001     | John Doe | [john@example.com](mailto:john@example.com) | 01712345678 |         | 2026-08-20 | 15:00 | waiting_for_service |

The Google Sheets node uses the **Append** operation, so a new session record is added when the workflow reaches this branch.

> **Note:** In the current version of the workflow, Google Sheets is used for storing incomplete booking sessions when service information is missing. Successful appointments are currently handled through Google Calendar and are not yet written to the Google Sheets database.

---

# 7. Prepare Booking Data

When the required service is available, the workflow creates a unique booking ID.

Example:

```text
BF-20260818-041500
```

The workflow prepares:

```text
booking_id
intent
customer_name
email
phone
service
date
time
status
```

The initial status is:

```text
ready_to_check
```

---

# 8. Validate Request

The **Validate Request** Code node checks whether all required information is available.

Required information includes:

```text
customer_name
email
phone
service
date
time
```

If information is missing, it is added to:

```text
missing_information
```

The workflow also generates:

```text
ready_for_availability
```

which determines whether the request is ready for calendar availability checking.

---

# 📅 9. Google Calendar Availability Check

The workflow connects to a Google Calendar named:

```text
BookFlow Appointments
```

The requested appointment time is checked against existing calendar events.

The workflow checks a 30-minute appointment window.

For example:

```text
Date: 2026-08-20
Time: 15:00
Duration: 30 minutes
```

The workflow searches the calendar for events during that period.

---

# 🔍 10. Check Calendar Availability

The **Check Calendar Availability** Code node analyzes the calendar response.

It determines:

```text
has_event
event_count
```

Example:

```json
{
  "has_event": false,
  "event_count": 0
}
```

means the requested slot has no conflicting event.

If:

```json
{
  "has_event": true,
  "event_count": 1
}
```

the requested slot is considered unavailable.

---

# 11. Slot Available?

The workflow uses an IF node to determine whether the requested appointment slot is available.

### Available

```text
Slot Available?
      ↓
Create an event
```

### Not Available

```text
Slot Available?
      ↓
Slot Not Available
```

---

# 📆 12. Create Google Calendar Event

When the requested slot is available, the workflow creates a Google Calendar event.

The event uses:

* Appointment date
* Appointment time
* 30-minute duration

The event is created inside:

```text
BookFlow Appointments
```

---

# ✅ 13. Booking Confirmation

After the Google Calendar event is created successfully, the workflow returns a confirmation response.

Example:

```text
Hi John Doe!

Your appointment has been successfully booked.

Service: Consultation
Date: 2026-08-20
Time: 15:00

Thank you for choosing BookFlow AI.
```

---

# ❌ 14. Slot Not Available

If the requested time already contains a calendar event, the workflow does not create another event.

Instead, it returns:

```text
Hi John Doe!

Sorry, the requested time slot is not available.

Service: Consultation
Date: 2026-08-20
Time: 15:00

Please choose another date or time.
```

This helps prevent appointment conflicts.

---

# 🛠️ Technologies Used

| Technology          | Purpose                                 |
| ------------------- | --------------------------------------- |
| **n8n**             | Workflow automation                     |
| **Google Gemini**   | AI-powered request understanding        |
| **Google Calendar** | Appointment scheduling and availability |
| **Google Sheets**   | Conversation session storage            |
| **REST API**        | External system communication           |
| **Webhook**         | Receiving appointment requests          |
| **JavaScript**      | Data processing and validation          |
| **JSON**            | Structured data exchange                |

---

# 🔐 Authentication & Security

The workflow uses credentials for connecting external services.

Main integrations include:

* Google Gemini API
* Google Sheets OAuth2
* Google Calendar OAuth2

Sensitive credentials should never be included in the GitHub repository.

### Security Best Practices

* Keep API keys private
* Use n8n Credentials
* Use OAuth2 where possible
* Do not hard-code secrets
* Never commit private credentials to GitHub
* Remove sensitive IDs or credentials from publicly shared workflow files when necessary

---

# 🧪 Example Test Request

You can test the webhook with:

```bash
curl -X POST "YOUR_N8N_WEBHOOK_URL" \
-H "Content-Type: application/json" \
-d '{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "01712345678",
  "message": "I want to book a consultation on August 20, 2026 at 3 PM."
}'
```

---

# 📤 Expected Booking Flow

For a complete request:

```text
Webhook
   ↓
Edit Fields
   ↓
AI Agent
   ↓
Parse Appointment Data
   ↓
Check Service
   ↓
Prepare Booking Data
   ↓
Validate Request
   ↓
Check Calendar
   ↓
Slot Available?
   ↓
Create Calendar Event
   ↓
Booking Confirmation
```

---

# 📤 Example AI Output

```json
{
  "intent": "book_appointment",
  "customer_name": "John Doe",
  "email": "john@example.com",
  "phone": "01712345678",
  "service": "Consultation",
  "date": "2026-08-20",
  "time": "15:00",
  "missing_information": []
}
```

---

# 📊 Current Google Sheets Flow

When the customer does not provide a service:

```text
Customer Request
      ↓
AI Agent
      ↓
Service Missing
      ↓
Create Session
      ↓
Google Sheets
      ↓
Ask for Service
```

The session is stored with:

```text
status = waiting_for_service
```

This creates the foundation for a multi-step appointment conversation.

---

# 💡 Real-World Use Cases

BookFlow AI can be adapted for many appointment-based businesses.

### 🦷 Dental Clinics

Patients can request:

```text
I want to book a dental checkup tomorrow at 4 PM.
```

### 🏥 Medical Clinics

Patients can request:

```text
I need a consultation on Friday at 10 AM.
```

### 💇 Salons

Customers can request:

```text
Can I book a haircut tomorrow at 5 PM?
```

### 💼 Consultants

Clients can request:

```text
I want to schedule a consultation next Monday at 2 PM.
```

### 📚 Tutors

Students can request:

```text
I want to book a mathematics session on Saturday at 6 PM.
```

---

# 🎯 Project Objectives

The main objective of BookFlow AI is to demonstrate how AI and workflow automation can solve a real-world appointment scheduling problem.

The project combines:

```text
AI
+
Workflow Automation
+
API Integration
+
Calendar Automation
+
Data Management
```

to create an intelligent appointment booking workflow.

---

# 📈 Benefits

BookFlow AI can help businesses:

* Reduce manual appointment management
* Save administrative time
* Reduce scheduling conflicts
* Improve customer experience
* Process natural-language requests
* Automate repetitive tasks
* Centralize appointment scheduling
* Integrate multiple business tools
* Build scalable automation workflows

---

# 🔮 Future Improvements

The current workflow provides the foundation for a larger AI appointment management system.

Future improvements could include:

* Store successful bookings in Google Sheets
* Save Google Calendar Event ID with each booking
* Appointment cancellation
* Appointment rescheduling
* Session-based conversations
* Automatic follow-up messages
* Email confirmations
* WhatsApp integration
* Telegram integration
* SMS notifications
* Appointment reminders
* Multiple staff calendars
* Business-hour validation
* Time-zone handling
* CRM integration
* Payment integration
* Customer history
* Admin dashboard
* AI conversational booking assistant
* Voice-based appointment booking

---

# 🗂️ Suggested Project Structure

```text
BookFlow-AI/
│
├── README.md
│
├── workflow/
│   └── bookflow-ai-workflow.json
│
├── screenshots/
│   ├── workflow.png
│   ├── google-calendar.png
│   ├── google-sheets.png
│   └── booking-confirmation.png
│
└── docs/
    └── project-documentation.md
```

---

# 📸 Project Screenshots

Recommended screenshots for the GitHub repository:

### 1. Complete n8n Workflow

Show the complete automation workflow from Webhook to Booking Confirmation.

### 2. AI Agent

Show the Google Gemini AI Agent and its structured output instructions.

### 3. Google Calendar

Show the BookFlow Appointments calendar with a created appointment.

### 4. Google Sheets

Show the Conversation Sessions sheet containing incomplete booking sessions.

### 5. Webhook Test

Show a successful webhook request and workflow execution.

### 6. Booking Confirmation

Show the successful appointment confirmation response.

---

# 🧠 What This Project Demonstrates

This project demonstrates practical experience with:

* AI automation
* n8n workflow development
* Google Gemini integration
* Google Calendar API
* Google Sheets integration
* REST API integration
* Webhooks
* JSON processing
* JavaScript data transformation
* Conditional logic
* Data validation
* OAuth2 authentication
* Calendar availability checking
* Appointment automation
* Business process automation

---

# 📚 Learning Outcomes

Through this project, I explored how AI and workflow automation can be combined to build practical business solutions.

Key areas demonstrated include:

* Designing end-to-end automation workflows
* Integrating AI models into business workflows
* Processing natural-language customer requests
* Converting unstructured data into structured JSON
* Connecting Google services with n8n
* Working with REST APIs and Webhooks
* Validating business information
* Checking calendar availability
* Automating appointment scheduling
* Building workflows that can be extended into larger AI systems

---

# ⭐ Project Highlights

**Project Name:** BookFlow AI – Appointment Booking Automation

**Category:** AI Automation / Workflow Automation

**Primary Platform:** n8n

**AI Model:** Google Gemini

**Calendar:** Google Calendar

**Database / Session Storage:** Google Sheets

**Integration:** REST APIs + Webhooks

**Main Function:** AI-powered appointment intake and scheduling

**Workflow:**

```text
Webhook
→ AI Understanding
→ Data Parsing
→ Validation
→ Calendar Availability
→ Appointment Creation
→ Confirmation
```

---

# 👨‍💻 Author

**Apu Ghosh**

**AI Automation Specialist | n8n Workflow Automation | API Integration | AI Agents**

---

# 📄 License

This project is created for educational, portfolio, and demonstration purposes.

You are free to explore and modify the workflow for your own learning and automation projects.
