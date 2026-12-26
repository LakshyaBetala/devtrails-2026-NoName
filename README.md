# GigShield AI  
### Parametric Income Protection for India's Delivery Partners



**On this page** · [Problem Statement](#problem-statement) · [Persona Focus](#-persona-focus) · [Core Mission](#core-mission) · [Constraints (Strictly Followed)](#constraints-strictly-followed) · [Platform Choice](#-platform-choice)

## Problem Statement

India’s gig economy delivery partners (Zomato, Swiggy, Zepto, etc.) frequently lose **20–30% of their monthly income** due to uncontrollable external disruptions such as extreme weather, pollution, or sudden social closures.

Currently, there is **no income protection system** for such losses.

👉 GigShield AI solves this by providing **AI-powered parametric insurance** that automatically compensates workers for lost income.



## 🎯 Persona Focus

We focus on:

- 🍔 Food Delivery Partners (Zomato, Swiggy)
- 🛒 Q-Commerce Partners (Zepto, Blinkit)

📌 These workers:
- Earn daily/weekly income
- Are highly affected by external disruptions
- Need **fast, automated payouts**


## Core Mission

To eliminate **income loss caused by uncontrollable external disruptions** by providing:

- Automated insurance coverage  
- Instant claim processing  
- Weekly affordable pricing  



## Constraints (Strictly Followed)

- ✅ Covers **LOSS OF INCOME ONLY**
- ❌ No health insurance
- ❌ No accident coverage
- ❌ No vehicle repair claims
- ✅ Weekly pricing model


## 📱 Platform Choice

We chose a **Mobile-first application (React Native)** because:

- Delivery partners are always on-the-go
- Faster accessibility during work hours
- Better integration with GPS and real-time tracking



## Application Workflow

### Step-by-Step Flow

1. **User Registration**
   - Delivery partner signs up
   - Links platform ID (Zomato/Swiggy/Zepto)

2. **Risk Profiling (AI-Based)**
   - System analyzes:
     - Location
     - Historical weather patterns
     - Delivery activity

3. **Weekly Policy Creation**
   - User subscribes to a **weekly insurance plan**

4. **Real-Time Monitoring**
   - System continuously checks:
     - Weather APIs
     - Pollution levels
     - Social disruptions

5. **Parametric Trigger Detection**
   - If threshold conditions are met → claim auto-triggered

6. **Automatic Claim Initiation**
   - No manual filing required

7. **Instant Payout**
   - Compensation credited to user wallet (simulated)


## 📖 Persona-Based Scenarios

### 🌧️ Monsoon Scenario
A Zomato rider in Mumbai cannot work due to heavy rainfall and waterlogging.

👉 System detects rainfall > threshold →  
👉 Calculates 4-hour income loss →  
👉 Auto payout triggered

### 🚫 Social Disruption Scenario
A Zepto partner cannot access pickup zones due to sudden local strike.

👉 System validates zone closure →  
👉 Partial income compensation issued


## 💰 Weekly Premium Model (CRITICAL)

### Why Weekly?
Gig workers operate on a **weekly earning cycle**, so insurance must align with their cash flow.


###  Dynamic Premium Calculation

Base Premium: ₹50/week

Adjustments:
- +₹20 → High flood-risk area  
- +₹10 → High pollution zone  
- -₹10 → Low-risk zone  

👉 Final Premium Range: ₹50 – ₹100/week



### AI-Based Pricing
- Uses historical weather + disruption data
- Adjusts pricing dynamically per location



## Parametric Triggers

### Environmental Triggers
- Rainfall > 20mm/hr  
- AQI > 300  
- Temperature > 45°C  

### Social/Operational Triggers
- Curfew / lockdown  
- Local strikes  
- Platform outage  

👉 Important:  
Only triggers that **cause income loss** are considered.


## AI/ML Integration

### 1. Risk Assessment
- Predicts high-risk zones
- Helps determine premium pricing

### 2. Fraud Detection
- Detects abnormal claim behavior
- Prevents duplicate claims

### 3. Location Validation
- Verifies user presence in affected zone
- Prevents GPS spoofing


## Tech Stack

### Frontend
- React Native (Mobile App)

### Backend
- Node.js  
- Prisma ORM  
- PostgreSQL  

### AI/ML
- Python (Microservices)
- ML models for:
  - Risk scoring
  - Fraud detection

### Integrations
- OpenWeatherMap API  
- Mock Traffic / Social APIs  
- Payment Gateway (Razorpay Test / UPI Simulator)



## 📊 Key Features

- ✅ AI-based risk scoring  
- ✅ Dynamic weekly premium  
- ✅ Automated claim triggering  
- ✅ Instant payout simulation  
- ✅ Fraud detection system  
- ✅ Analytics dashboard  



## Analytics Dashboard

###  For Workers
- Earnings protected  
- Active coverage  
- Claim history  

### For Admin
- Risk distribution  
- Claim patterns  
- Loss ratios  
- Predictive insights  


## Development Plan

### Phase 1 (Current)
- Idea design  
- Architecture planning  
- README + prototype  

### Phase 2
- Registration system  
- Premium calculation  
- Automated triggers  

### Phase 3
- Fraud detection  
- Dashboard  
- Payment simulation  


## Team Details

- Team Name: (Your Team Name)
- Members:
  - Shubham Bhandari [RA2311003012063]
  - Lakshya Betala [RA2311003012059]
  - Vani Jaiswal [RA2311003012069]
  - Ankit Jain H [RA2311003012349]

## Video link
   https://youtu.be/474cm5CG8xw

## Innovation Highlights

- Zero-touch claim system (no manual filing)
- Hyper-local AI-based pricing
- Real-time parametric insurance model
- Built specifically for Indian gig economy


## Conclusion

GigShield AI transforms traditional insurance into a **real-time, automated safety net** for delivery partners, ensuring:

- Financial stability  
- Faster payouts  
- Reduced risk exposure  

-----------------------------------------------------------------------------------------------------------------------
