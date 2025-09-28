# Innovx EdgeAI Safety System

## 🏢 Company Overview
**Innovx** is a cutting-edge technology company based in Morocco, specializing in Edge AI and TinyML solutions for industrial safety applications.

## 🎯 Project Description
The Innovx EdgeAI Safety System is a comprehensive IoT solution that combines ESP32-CAM hardware with TinyML models to provide real-time safety monitoring and alert systems for industrial environments.

## 🚀 Key Features

### 🔧 Hardware Components
- **ESP32-CAM Module**: High-performance microcontroller with camera capabilities
- **TinyML Integration**: On-device machine learning for real-time inference
- **WiFi Connectivity**: Seamless integration with existing network infrastructure
- **Low Power Design**: Optimized for continuous operation

### 🤖 AI/ML Capabilities
- **Real-time Object Detection**: Identify safety hazards and personnel
- **Anomaly Detection**: Detect unusual patterns in industrial environments
- **Predictive Maintenance**: Early warning system for equipment failures
- **Custom Model Training**: EdgeImpulse integration for rapid model development

### 📊 Dashboard Features
- **Real-time Monitoring**: Live camera feeds and AI insights
- **Alert Management**: Instant notifications for safety violations
- **Data Analytics**: Historical trends and performance metrics
- **Multi-device Support**: Manage multiple ESP32-CAM units

## 📁 Project Structure

```
Innovx_EdgeAI_SafetySystem/
│
├── docs/                           # Documentation
│   ├── Deployment_Playbook.pdf     # Complete deployment guide
│   ├── Proposal_Document_Template.docx  # Business proposal template
│   └── Training_Program_Outline.pdf     # Training materials
│
├── firmware/                       # ESP32-CAM firmware
│   └── esp32_cam_tinymodel_example/
│       ├── main.cpp                # Main firmware code
│       ├── model_data.h           # TinyML model definitions
│       └── README.md              # Firmware documentation
│
├── model_training/                 # ML model development
│   ├── EdgeImpulse_Project_Setup.md    # EdgeImpulse configuration
│   ├── data_collection_guide.md        # Data collection procedures
│   └── model_deployment.md             # Model deployment guide
│
├── dashboard/                      # Web dashboard
│   ├── backend/                    # Python Flask API
│   │   ├── api_endpoints.py       # REST API endpoints
│   │   ├── database_schema.sql   # Database structure
│   │   └── README.md              # Backend documentation
│   ├── frontend/                   # Web interface
│   │   ├── index.html             # Main dashboard page
│   │   ├── app.js                 # JavaScript functionality
│   │   └── styles.css             # CSS styling
│   └── deployment_guide.md        # Dashboard deployment
│
└── README.md                       # This file
```

## 🛠️ Technology Stack

### Hardware
- **ESP32-CAM**: Microcontroller with camera
- **Arduino IDE**: Development environment
- **TinyML**: On-device machine learning

### Software
- **Python Flask**: Backend API server
- **HTML/CSS/JavaScript**: Frontend dashboard
- **SQLite/PostgreSQL**: Database management
- **EdgeImpulse**: ML model development platform

### Cloud & Deployment
- **Docker**: Containerization
- **Nginx**: Web server
- **MQTT**: IoT communication protocol

## 🚀 Quick Start

### 1. Hardware Setup
```bash
# Clone the repository
git clone https://github.com/jobforahmad-ux/Innovx_EdgeAI_SafetySystem.git
cd Innovx_EdgeAI_SafetySystem

# Install Arduino IDE and ESP32 board support
# Follow firmware/esp32_cam_tinymodel_example/README.md
```

### 2. Model Training
```bash
# Set up EdgeImpulse project
# Follow model_training/EdgeImpulse_Project_Setup.md

# Collect training data
# Follow model_training/data_collection_guide.md
```

### 3. Dashboard Deployment
```bash
# Set up backend
cd dashboard/backend
pip install -r requirements.txt
python api_endpoints.py

# Set up frontend
cd ../frontend
# Open index.html in web browser
```

## 📋 Use Cases

### Industrial Safety
- **PPE Detection**: Ensure workers wear safety equipment
- **Hazard Identification**: Detect dangerous situations
- **Access Control**: Monitor restricted areas
- **Emergency Response**: Rapid incident detection

### Quality Control
- **Defect Detection**: Identify product quality issues
- **Process Monitoring**: Ensure proper manufacturing procedures
- **Inventory Management**: Track materials and tools

### Predictive Maintenance
- **Equipment Monitoring**: Detect early signs of failure
- **Vibration Analysis**: Monitor machine health
- **Temperature Monitoring**: Prevent overheating

## 🌍 Market Applications

### Morocco & MENA Region
- **Manufacturing**: Automotive, textile, food processing
- **Mining**: Safety monitoring in extraction sites
- **Construction**: Site safety and progress monitoring
- **Agriculture**: Smart farming and livestock monitoring

### Global Opportunities
- **Smart Cities**: Traffic monitoring and urban safety
- **Healthcare**: Patient monitoring and safety systems
- **Retail**: Customer behavior analysis and security
- **Energy**: Power plant monitoring and safety

## 📞 Contact Information

**Innovx Technology Solutions**
- **Location**: Morocco
- **Email**: contact@innovx.ma
- **Website**: www.innovx.ma
- **LinkedIn**: /company/innovx-morocco

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

We welcome contributions from the community! Please read our contributing guidelines and submit pull requests for any improvements.

## 📈 Roadmap

### Phase 1 (Q1 2025)
- [x] Basic ESP32-CAM firmware
- [x] Simple object detection model
- [x] Web dashboard prototype

### Phase 2 (Q2 2025)
- [ ] Advanced ML models
- [ ] Multi-camera support
- [ ] Mobile app integration

### Phase 3 (Q3 2025)
- [ ] Cloud integration
- [ ] Advanced analytics
- [ ] Enterprise features

---

**Built with ❤️ by Innovx Team in Morocco**
