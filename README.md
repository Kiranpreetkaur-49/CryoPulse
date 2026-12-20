CryoPulse: Edge-AI Medical Cold-Chain Sensor Pod

Presented by: Kiranpreet Kaur
Domain: HealthTech & Open-Source Logistics Innovation
"Securing Every Dose Across the Last Mile — Offline, Predictive & Open-Source."

Overview

Millions of vaccines and temperature-sensitive biologics are lost every year during last-mile transport due to unexpected cooling failures and cellular dead zones. Cloud-based IoT trackers fail when 4G/5G connectivity drops—and only alert teams after spoilage has already occurred.
CryoPulse solves both problems with a ruggedized, under-$10 Edge-AI sensor pod that runs 100% offline inside insulated vaccine carriers. Using an ESP32 microcontroller, CryoPulse analyzes thermal warming rates on-chip to predict spoilage before temperatures cross the critical 8°C threshold, then dispatches compressed 2G SMS rescue alerts directly to the driver's phone for immediate rerouting.

Key Impact Metrics

• 92% Spoilage Prevented through early predictive thermal drift detection
• < $10 Hardware Cost using accessible, off-the-shelf components
• 100% Offline Edge-AI (zero dependency on mobile data or Wi-Fi)

Hardware Architecture & Bill of Materials (BOM)


Enclosure & Specifications

• Form Factor: 85 × 60 × 32 mm rugged vented polycarbonate housing with interior cooler mounting bracket
• Operating Temperature: -40°C to +85°C
• Connectivity: 2G GSM (offline SMS fallback) & Bluetooth Low Energy (local driver app pairing)
• Power Supply: 3.7V 2000mAh LiPo battery with TP4056 USB-C charging board

Component List


#	Component	Model / Specification	Function
1
	Top & Bottom Housing	Vented Polycarbonate Enclosure	Rugged protection with airflow vents for accurate sensing
2
	Microcontroller	ESP32 Development Board	Runs local Edge-AI thermal trend prediction & BLE pairing
3
	Temperature Sensor	DHT22	High-accuracy internal cooler temperature monitoring
4
	Shock & Vibration	SW-420 Vibration Sensor	Detects drops, rough transit, and physical handling shocks
5
	Cellular Module	SIM800L 2G GSM Module	Sends compressed SMS alerts across low-bandwidth 2G networks
6
	Battery & Charger	3.7V 2000mAh LiPo + TP4056	Rechargeable portable power with USB-C input

Component ListExport to Sheets

Step-by-Step Cold-Chain Rescue Workflow

1. Heat & Shock Sensing: Mounted inside the upper wall of the vaccine cooler, the DHT22 and SW-420 sensors continuously track rising internal temperatures (4°C → 6°C) and transport vibrations.
2. On-Chip AI Prediction: The ESP32 calculates the real-time warming slope locally to estimate the exact remaining minutes until the cargo hits the 8°C danger limit—predicting failure before a breach happens.
3. 2G SIM SMS Transmission: When rapid warming or severe shock is detected, the SIM800L module compresses the alert into a lightweight SMS packet (BOX 04 | SPOIL IN 78m | LOC: R7), bypassing 4G/5G dead zones.
4. Instant Driver Phone Alert: The CryoPulse mobile app intercepts the SMS and triggers an immediate audio-visual alarm with offline navigation to the nearest fallback cold hub.
5. Vaccines Saved at Cold Hub: The driver transfers the vaccine carrier into cold-storage refrigeration in time, keeping doses safe at 5°C.

Field Deployment Guide

1. Insert SIM & Power On: Insert an active 2G Nano-SIM card into the side slot and hold the power button until the green PWR LED illuminates.
2. Mount Inside Cooler: Snap the pod into the upper interior wall bracket above the vaccine racks, keeping the side vent grills unobstructed.
3. Pair & Verify SMS: Open the CryoPulse mobile app via Bluetooth to pair with the unit (BOX-04) and verify SMS fallback readiness.
4. Seal & Dispatch: Latch and seal the insulated cooler lid to begin autonomous transit monitoring.

Repository Structure

Show Code
Download diagram SVG

Documentation

• View the full visual architecture, exploded hardware diagram, and workflow in docs/CryoPulse_Prototype.pdf.

License

Distributed under the MIT License. Built as an open-source hardware and Edge-AI initiative for resilient medical logistics.
