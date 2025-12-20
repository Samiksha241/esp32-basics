ESP32 + DHT11 Temperature & Humidity Monitoring

# Overview
This project demonstrates basic sensor interfacing and cloud connectivity using an ESP32 and a DHT11 sensor.  
The system reads temperature and humidity values and uploads them to ThingSpeak for visualization.

Note: This project monitors temperature and humidity only. It is not a full weather monitoring system.

# Hardware Used
- ESP32 Dev Module
- DHT11 Temperature & Humidity Sensor
- 10kΩ Pull-up Resistor
- Jumper wires

# Cloud Platform
- ThingSpeak
- Field 1: Temperature (°C)
- Field 2: Humidity (%)

# Output
- Serial Monitor displays live sensor values
- Data visualized on ThingSpeak dashboard

# Media

https://github.com/user-attachments/assets/91835a01-db7f-404a-a92b-e14691b6b8df

 # Future Improvements
- Use DHT22 for better accuracy
- Add timestamp-based logging
- Add alerts for threshold values
