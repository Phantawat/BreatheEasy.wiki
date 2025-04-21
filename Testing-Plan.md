# 🧪 Testing Plan

This testing plan outlines the approach, tools, and results used to verify the functionality, reliability, and performance of the **BreatheEasy** system.

---

## 📌 1. Introduction

The BreatheEasy platform monitors indoor air quality using real-time sensor data, combined with outdoor air quality and weather information. This testing plan ensures that the system functions correctly, remains performant, and delivers a seamless user experience.

---

## 🎯 2. Objectives

- ✅ Validate **frontend components** and UI behavior
- ✅ Ensure **backend APIs** return accurate responses and handle errors gracefully
- ✅ Test **system stability** under concurrent requests using performance tools

---

## 📦 3. Scope of Testing

| In Scope                              | Out of Scope        |
|---------------------------------------|---------------------|
| AQICN Dashboard interactions          | User Authentication |
| Sensor, Weather, AQICN APIs           | OAuth or Login flows|
| Performance tests on key endpoints    | Admin panels        |
| Frontend chart rendering & updates    | Offline capabilities|

---

## 🧪 4. Test Types

| Type          | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| Functional    | Validate correctness of UI and API features                                 |
| Integration   | Ensure frontend and backend communicate properly                            |
| Performance   | Stress-test backend endpoints using JMeter with simulated user traffic      |

---

## 🧠 5. Test Design

### 5.1 Techniques Used

- **Black Box Testing**  
  Focused on inputs/outputs without knowledge of internal code.  
  - Selenium used to test UI interactions and visibility.  
  - API responses tested using `unittest`.

- **Error Guessing**  
  Based on intuition about potential failure points.  
  - Simulated scenarios: missing data, slow response, button disabled state.

### 5.2 Test Items

| Item                  | Tools Used           |
|-----------------------|----------------------|
| API endpoints         | Unittest, JMeter     |
| Frontend UI           | Selenium, Cypress    |
| Backend Schema/Errors | Unittest             |

### 5.3 Sample Test Scenarios

| Scenario                  | Description |
|---------------------------|-------------|
| API Behavior              | Validate response correctness from `/aqicn`, `/sensor`, `/weather` |
| UI Data Binding           | Ensure charts and cards show latest values from backend |
| Button Loading State      | Verify the submit button is disabled while waiting for data |
| Load Testing with JMeter  | Simulate 50+ users hitting endpoints simultaneously |
| Missing Data Handling     | Test system reaction when a selected date has no data |

---

## ❌ 6. Issues Identified

- **MySQL Connection Limit:**  
  The iot.cpe.ku.th database restricts concurrent connections to **5**.  
  Heavy queries or simultaneous API calls may cause:
  - `500 Internal Server Errors`
  - Disconnected or stalled backend responses

### 🔧 Temporary Fix:
- Limit application DB connection pool to **2 connections**
- Retry logic or client throttling can improve reliability

---

## 📂 Test Files Location

| Test Suite        | Path                             |
|-------------------|----------------------------------|
| API Tests         | `/backend/tests/test_aqicn_api.py` |
| UI Tests          | `/frontend/cypress/e2e`          |
| JMeter Plan       | `/tests/jmeter/breatheeasy.jmx`  |




