# 🚁 Drone & Deep Learning–Based Railway Inspection System

An end-to-end automated railway fault detection system using drone-captured video, deep learning (TinyViT), Azure Blob Storage, and a full-stack Node.js web application. The system enables hands-off inspection with real-time fault classification, visualization, and reporting.



## 📌 Key Features

- 📹 **Drone video ingestion** with 4K footage of railway tracks  
- 🧠 **TinyViT Vision Transformer** for binary defect classification (**97.5% accuracy**)  
- 🧼 **Preprocessing pipeline** with OpenCV and NumPy (resizing, edge detection, histogram equalization, etc.)  
- ☁️ **Azure Blob Storage** for scalable cloud storage of raw and processed media  
- 🔄 **Automated inference pipeline** triggered on video upload  
- 🌐 **Node.js + Express** REST API backend  
- 🗃️ **MongoDB** for storing fault metadata (track name, timestamp, image, confidence)  
- 📊 **Real-time dashboard** for railway operators with secure media access  
- 🛡️ **Secure streaming** using SAS tokens (no direct blob access)  



##  Acknowledgements

This project was developed by **Elisha Mary Thomas**, **Gayatri Lakshmi**, **Sneha Athota**, and **Zoya Muneeb** as part of our **Senior Design Capstone (COE491)** at the **American University of Sharjah**, under the supervision of **Dr. Abdulrahman Al-Ali**, **Dr. Salam Dhou**, and **Dr. Mohammad Jaradat**.

We also acknowledge the contributors of the datasets used:
- *Data in Brief* – Railway Fault Dataset  
- *Salmane Unus* – Railway Fault Detection on Kaggle  
