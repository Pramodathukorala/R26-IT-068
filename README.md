# R26-IT-068
# Poultry Pulse: AI-Powered Smart Farming System

Poultry Pulse is a comprehensive smart farming solution that integrates Artificial Intelligence (AI), Computer Vision, and Internet of Things (IoT) technology to digitize and optimize poultry management. 
The system consists of four specialized modules designed to monitor behavior, automate grading, diagnose diseases, and protect livestock from predators.

##  System Components

### 1. Chicken Behavior & Crowding Detection
This module monitors flock density and identifies abnormal behaviors to prevent suffocation and stress-related losses.

* Key Features:
    - Live View Toggle: Switch between "Normal Mode" and "Detection Mode" (AI Bounding Boxes).
    - Emergency Mute/Dismiss: Silence crowding alerts after manual inspection.
* Visualizations:
    - Crowding Intensity Gauge: Real-time meter showing Low, Medium, or High crowding levels.
    - Movement Heatmap: Grid-based map identifying high-traffic "Hot Zones" in the coop.
    - Activity Timeline: 24-hour line chart tracking spikes in flock activity.

### 2. Automated Egg Grading System (IoT)
Integrated with Raspberry Pi and conveyor sensors to automate the sorting and quality control of eggs.

* Key Features:
    - Live Stream Overlays: Real-time "Clean" or "Dirty" labeling with AI confidence percentages.
    - IoT Status Indicators: Connectivity monitoring for Raspberry Pi, load cells, and motors.
    - Manual Override: Option to force-mark eggs if manual correction is needed.
* Visualizations:
    - Quality Distribution: Pie chart showing the ratio of Clean vs. Dirty eggs.
    - Weight Categories: Bar chart classifying eggs into Small, Large, or Jumbo sizes.
    - Hourly Throughput: Line chart tracking the number of eggs processed per hour.

### 3. AI Disease Identification (Diagnostic Tool)
A professional-grade diagnostic module using YOLOv8 to identify poultry diseases via fecal and physical symptom analysis.

* Key Features:
    - Dual-Capture Interface: Dedicated modes for "Scan Fecal" and "Scan Body."
    - Analysis Result: Detailed disease names (e.g., Coccidiosis) with color-coded risk levels.
    - Side-by-Side Comparison: Compare the captured image with AI training samples for validation.
* Visualizations:
    - Confidence Meter: Gauge chart showing the statistical accuracy of the diagnosis.
    - Disease Prevalence: Pie chart visualizing historical data on disease outbreaks in the farm.
    - Symptom Heatmap: Grad-CAM visualization highlighting the specific area that triggered the AI detection.

### 4. Predator Detection (Snake & Scorpion)
A specialized security module utilizing NIR and UV imaging to detect nocturnal predators.

* Key Features:
    - Mode Switcher: Toggle between NIR (for Snakes) and UV (for Scorpions).
    - Panic/Alarm Button: Remote command to trigger physical farm sirens or lights.
    - Target Locking: Red "Crosshair" tracking system once a predator is identified.
* Visualizations:
    - Flock Unrest Index: Gauge indicating chicken stress levels (high stress often signals a predator).
    - Threat Log: A timeline of recent intrusions including the specific zone and time.
    - Intrusion Heatmap: Mapping the most frequent entry points for predators.

##  Tech Stack
* Frontend: React Native .
* AI/ML: YOLOv8, Python, OpenCV.
* IoT Infrastructure: Raspberry Pi, Load Cells, NIR & UV Camera modules.
* Libraries: 
    - react-native-chart-kit (Data Visualization)
    - react-native-reanimated (Alert & Pulse Animations)
    - lucide-react-native (Iconography)

