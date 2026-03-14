# eco-sort-waste-scanner
AI powered Smart Waste Segregation Monitoring System with image scanner and bin recommendation.
Smart Waste Segregation and Monitoring System
📌 Project Details

The Smart Waste Segregation and Monitoring System is an AI-based platform designed to improve waste management in cities. The system allows users to upload or scan images of waste, and the AI model detects the waste type and provides instructions on how to properly segregate it.

The platform also enables citizens to report waste complaints along with their location, helping municipal authorities monitor and resolve issues efficiently. Each complaint can be tracked through different stages until it is resolved.

🎯 Objective

Promote proper waste segregation

Reduce environmental pollution

Help municipalities monitor waste complaints

Improve waste collection efficiency using AI technology

🚀 Features
1️⃣ AI Waste Detection

Users can upload or capture images of waste

AI analyzes the image and detects the waste item

Displays the Detected Item and Waste Category

Supported Categories:

Wet Waste

Dry Waste

Hazardous Waste

E-Waste

2️⃣ Waste Segregation Guidance

After detection, the system provides:

Waste type

Segregation instructions

Recommended bin for disposal

Example:
Plastic Bottle → Dry Waste → Blue Bin

3️⃣ Waste Complaint Reporting

Citizens can:

Report waste problems

Upload images of garbage

Provide a description of the issue

4️⃣ Location Tracking

The system captures the user's location when reporting complaints and displays it for municipal authorities.

5️⃣ Complaint Status Monitoring

Authorities can update the complaint status:

Pending

Work in Process

Resolved

Users can track the progress of their complaint.

🛠 Technologies Used

Frontend

HTML

CSS

JavaScript

Backend

Python

Flask

AI / Machine Learning

YOLO Object Detection

OpenCV

⚙️ Setup Instructions
Step 1: Clone the Repository
git clone https://github.com/your-repository-name.git
Step 2: Navigate to Project Folder
cd smart-waste-system
Step 3: Install Required Libraries
pip install ultralytics opencv-python flask
Step 4: Run the Application
python app.py
Step 5: Open in Browser
http://localhost:5000
📂 Project Structure
smart-waste-system
│
├── app.py
├── waste_detection.py
├── dataset
├── model
├── templates
│   ├── index.html
│   ├── complaint.html
│
├── static
│   ├── css
│   ├── js
│
└── README.md
📈 Expected Outcome

Better waste segregation practices

Faster complaint resolution

Improved waste monitoring for municipalities

Cleaner and smarter cities ♻️🌍
