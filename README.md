# 🚗 Smart Parking System (IoT Project)

This is my **IoT-based Smart Parking System** project made using **Arduino UNO + NodeMCU (ESP8266)** with **IR sensors, Servo Motor, LCD, and Supabase** for cloud monitoring.  

##  Hardware Used
- Arduino UNO
- NodeMCU ESP8266
- IR Sensors (x6)
- Servo Motor
- LCD Display
- LEDs for parking slots

---

##  How It Works
1. **Arduino UNO**  
   - Reads IR sensors for 4 slots  
   - Controls LEDs and the servo motor  
   - Sends slot status to NodeMCU via Serial  

2. **NodeMCU**  
   - Connects to Wi-Fi  
   - Sends data to **Supabase database**  

3. **Web Dashboard (React + Supabase)**  
   - Displays live slot availability  
   - Allows monitoring from anywhere  


## 🚀 Features
- Automatic gate control  
- Real-time slot monitoring  
- LCD for availability  
- Cloud database integration  
- Web dashboard (React + Supabase)  
