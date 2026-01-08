# ESP32 Temperature & Humidity Monitoring using DHT11

This project demonstrates *temperature and humidity monitoring* using an *ESP32* and *DHT11 sensor*, with real-time data logging to the *ThingSpeak cloud* platform.

# Project Overview

The ESP32 reads temperature and humidity values from a DHT11 sensor and sends the data to ThingSpeak over Wi-Fi.  
The cloud dashboard visualizes sensor readings in real time.

# Components Used

- ESP32 Dev Module  
- DHT11 Temperature & Humidity Sensor  
- Breadboard  
- Jumper Wires  

# Software & Libraries

- Arduino IDE  
- ESP32 Board Package  
- DHT Sensor Library  
- ThingSpeak Library
- 

# Cloud Integration (ThingSpeak)

- Field 1 → Temperature (°C)  
- Field 2 → Humidity (%)  
- Update interval: 20 seconds

# Output

- Serial Monitor shows live sensor readings  
- ThingSpeak dashboard displays real-time graphs  

# Limitations

- DHT11 has limited accuracy and slow response time  
- Suitable for learning and indoor monitoring  
- Not recommended for precise environmental measurement  

# What I Learned

- Interfacing DHT sensors with ESP32  
- Handling invalid sensor values ("NaN")  
- Wi-Fi connection handling ("WL_CONNECTED")  
- Sending sensor data to cloud using ThingSpeak API  
- Debugging boot-mode and GPIO related issues  

# Future Improvements

- Upgrade to DHT22 / SHT31 sensor  
- Add alert notifications  
- Store long-term data for analysis  






