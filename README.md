# ✈️ The Flight Club

> “The first rule of Flight Club is: you do not talk about Flight Club.”

The Flight Club is an automated flight deal tracker that searches for cheap flights, compares prices against your saved targets, and instantly notifies subscribed users through WhatsApp and Email when a better deal is found.

This is the upgraded and final version of the original Flight Deals Finder project with:
- direct + indirect flight support
- email notifications
- customer subscriptions
- Google Forms integration
- stopover detection
- modular automation workflow

---

## 🚀 Features

✅ Direct flight search  
✅ Automatic fallback to indirect flights  
✅ Stopover information included in alerts  
✅ WhatsApp notifications using Twilio  
✅ Email notifications to all subscribed users  
✅ Google Forms customer signup system  
✅ Google Sheets integration using Sheety  
✅ Flight price comparison system  
✅ Modular project structure  
✅ API request caching using `requests-cache`

---

## 🧠 How The Project Works

1. The program reads destination data from a Google Sheet using the Sheety API.
2. It searches for direct flights using the Google Flights SerpAPI.
3. If no direct flights are found, it automatically searches for indirect flights.
4. The program compares the cheapest found price with the target price stored in the sheet.
5. If a cheaper deal is detected:
   - A WhatsApp notification is sent
   - An email is sent to every subscribed member of Flight Club
6. Flight details include:
   - departure airport
   - arrival airport
   - travel dates
   - price
   - stopover airport
   - number of stops

---

## 🧩 Flight Club Subscription System

Users can join the Flight Club through a Google Form.

The form collects:
- first name
- last name
- email address

Responses are automatically stored in a second Google Sheet which acts as the customer database for email notifications.

This allows the project to behave like a real flight-deal subscription service.

---

## 🧠 Workflow

```text
Google Form → Customer Sheet
                        ↓
Google Sheet → Flight Search → Price Comparison
                        ↓
      Direct Flight? → Yes → Send Alerts
                        ↓
                       No
                        ↓
              Search Indirect Flights
                        ↓
                Send Notifications
```

---

## 🔌 APIs Used

### 📄 Sheety API
Used to turn Google Sheets into a REST API for reading and updating data.

🔗 https://sheety.co/

---

### ✈️ SerpAPI (Google Flights)
Used to search real-world Google Flights data.

🔗 https://serpapi.com/google-flights-api

---

### 📩 Twilio API
Used for WhatsApp notifications when a cheap flight is found.

🔗 https://www.twilio.com/docs/whatsapp/quickstart

---

### 📧 SMTP (Gmail)
Used to send email notifications to all Flight Club members.

🔗 https://support.google.com/mail/

---

## ⚙️ Setup Guide

### 1. Clone The Repository

```bash
git clone https://github.com/Mohammad-Riaz/the-flight-club.git
cd the-flight-club
```

---

### 2. Install Dependencies

```bash
pip install requests python-dotenv requests-cache twilio
```

---

### 3. Create `.env`

```env
SHEET_ENDPOINT=your_sheety_endpoint
USERS_SHEET_ENDPOINT=your_users_sheet_endpoint

USERNAME=your_sheety_username
PASSWORD=your_sheety_password

SERPAPI_KEY=your_serpapi_key

TWILIO_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token

TWILIO_VIRTUAL_NUMBER=your_twilio_virtual_number
TWILIO_VERIFIED_NUMBER=your_verified_number
TWILIO_WHATSAPP_NUMBER=your_twilio_whatsapp_number

EMAIL_PROVIDER_SMTP_ADDRESS=smtp.gmail.com
MY_EMAIL=your_email@gmail.com
MY_EMAIL_PASSWORD=your_app_password
```

---

### 4. Prepare Google Sheets

#### Flight Deals Sheet

| City | IATA Code | Lowest Price |
|------|------|------|
| Paris | CDG | 54 |
| Frankfurt | FRA | 120 |
| Tokyo | HND | 500 |

---

#### Users Sheet

| First Name | Last Name | Email |
|------|------|------|
| John | Smith | john@gmail.com |
| Sarah | Ali | sarah@gmail.com |

---

### 5. Run The Program

```bash
python main.py
```

---

## 📬 Example Notification

### WhatsApp Alert

```text
Low price alert! Only GBP 203 to fly from London-STN to Frankfurt-FRA.

Departure: 2026-05-10
Return: 2026-05-20
```

---

### Indirect Flight Alert

```text
Low price alert! Only GBP 185 to fly from London-STN to Tokyo-HND.

Flight has 1 stop via Dubai (DXB).
```

---

## 🧠 Project Structure

```text
├── main.py
├── data_manager.py
├── flight_search.py
├── flight_data.py
├── notification_manager.py
├── .env
└── requirements.txt
```

---

## 🔥 Flight Club Rules

- The first rule of Flight Club is: you do not talk about Flight Club.
- The second rule of Flight Club is: always check for cheaper flights.
- If a cheap flight exists, Flight Club will find it.

---

## 🎯 What I Learned

- Working with multiple APIs together
- SMTP email automation
- Google Sheets automation
- API authentication
- Handling direct vs indirect flight logic
- Structuring larger Python projects
- Building real-world automation systems

---

## ⬆ Future Improvements

- Web dashboard
- Database integration
- User authentication
- Scheduled cloud deployment
- Currency conversion support
- Multi-origin flight searching

---

## 🛠 Technologies Used

- Python
- Requests
- Twilio
- Sheety API
- SerpAPI
- SMTP
- dotenv
- requests-cache

---

## 🎬 Final Note

Flight Club automates the boring part of flight hunting so users can focus on the fun part — booking cheap trips.