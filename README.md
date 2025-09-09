# Pulsepoint API Documentation

[![API Status](https://img.shields.io/badge/status-active-success.svg)](https://yourdomain.com/api)
[![Version](https://img.shields.io/badge/version-1.0-blue.svg)](https://yourdomain.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**PulsePoint API** documentation.  
This API enables you to integrate **Data, Airtime, Cable TV, and Electricity Bill** services into your apps and platforms.

---

## ðŸ“‘ Table of Contents
- [ Authentication](#-authentication)  
- [Base URL](#-base-url)  
- [Endpoints](#-endpoints)  
  - [Buy Data](#-buy-data)  
  - [Buy Airtime](#-buy-airtime)  
  - [Cable TV Subscription](#-cable-tv-subscription)  
  - [Electricity Bill Payment](#-electricity-bill-payment)  
- [Notes](#-notes)  
- [Developer](#-developer)  

---

## Authentication
All requests require an **Authorization Bearer Token** in the header:

```http
-H "Authorization: Bearer YOUR_API_KEY"
```

Replace `YOUR_API_KEY` with the token provided in your dashboard.

---

## Base URL
```
https://yourdomain.com/api/
```

---

## Endpoints

### Buy Data

**Endpoint:**  
```
POST /data
```

**Request Example:**
```bash
curl -X POST https://yourdomain.com/api/data -H "Authorization: Bearer b2g7x1f2d9" -H "Content-Type: application/json" -d '{
  "network": "1",
  "planID": "1001",
  "mobile_number": "08012345678",
  "pin": "1234"
}'
```

**Success Response:**
```json
{
  "success": true,
  "status": "success",
  "message": "Transaction success",
  "api_response": {
    "status": true,
    "data": {
      "current_status": "success",
      "reference": "de1998dae091fabdb470",
      "msg": "2348146428587 gifted you 20MB WhatsApp Daily Plan and expires on 08/09/2025 09:12:42. Data: 20MB @ N1.25/MB (Local). Reply with RWAD to this SMS to auto-renew. Rollover applies upon purchase of similar bundles. To manage your account, click: https://mtnapp.page.link/myMTNNGApp",
      "balance_after": 64,
      "amount": 24
    }
  }
}
```

---

### Buy Airtime

**Endpoint:**  
```
POST /airtime
```

**Request Example:**
```bash
curl -X POST https://yourdomain.com/api/airtime -H "Authorization: Bearer b2g7x1f2d9" -H "Content-Type: application/json" -d '{
  "network": "1",
  "amount": "500",
  "mobile_number": "08012345678",
  "pin": "1234",
  "airtime_type": "local"
}'
```

---

### Cable TV Subscription

**Endpoint:**  
```
POST /cable
```

**Request Example:**
```bash
curl -X POST https://yourdomain.com/api/cable -H "Authorization: Bearer b2g7x1f2d9" -H "Content-Type: application/json" -d '{
  "cable": "DSTV",
  "planID": "101",
  "iuc": "1234567890",
  "pin": "1234"
}'
```

**Success Response:**
```json
{
  "success": true,
  "status": "success",
  "message": "Transaction success",
  "data": { ... }
}
```

---

### Electricity Bill Payment

**Endpoint:**  
```
POST /bill
```

**Request Example:**
```bash
curl -X POST https://yourdomain.com/api/bill -H "Authorization: Bearer YOUR_USER_TOKEN" -H "Content-Type: application/json" -d '{
  "disco": "planID",
  "planID": "4",
  "meter_number": "1234567890",
  "meter_type": "prepaid",
  "amount": 1000,
  "pin": "1234"
}'
```

---

## Notes
- Replace all placeholders with actual values (`network`, `planID`, `mobile_number`, `iuc`, `meter_number`).  
- All requests **must** include the `Authorization` header.  
- Responses always include `success`, `status`, and `message`.  

---

## Developer
**Favour Adjenuvurhe**  
Passionate developer building **seamless API integrations** and **digital solutions**.  

— [GitHub](https://github.com/favouradjenuvurhe)  

---

> ©Pulsepoint API“ Seamless VTU & Bill Payment Integration 
