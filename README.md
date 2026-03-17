# DietTracker - Hybrid Android Application

DietTracker is a modern, full-stack mobile application designed to help users manage their daily nutrition and financial expenses in one integrated platform. 

## 🚀 Project Overview
This project uses a **Hybrid App Architecture**. The core business logic and UI are built using web technologies, while the mobile experience is delivered through a native Android container.

- **Web Core:** Built with React and Tailwind CSS for a responsive, high-performance user interface.
- **Android Container:** Developed using Kotlin and Jetpack Compose, utilizing `WebView` to bridge the web and native environments.

## ✨ Key Features
- **Integrated Tracking:** Log your meals and expenses simultaneously to see how your diet affects your budget.
- **Real-time Updates:** Instant calculation of total balance and daily spending.
- **Data Persistence:** Uses local storage to ensure your data is saved even after closing the app.
- **Native Navigation:** Supports the Android hardware back button for a seamless mobile experience.
- **Modern UI:** Clean, Material Design 3 inspired interface with a focus on usability.

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS, Lucide Icons.
- **Mobile:** Kotlin, Jetpack Compose, Android WebView API.
- **Development Tools:** Android Studio, Git, AI Studio Build.

## 📱 How it Works
The Android application acts as a native wrapper. It initializes a `WebView` that loads the hosted React application. The `BackHandler` in Kotlin is used to intercept system back-gestures, allowing users to navigate through their web history within the app.

## 👨‍💻 Developer
- **Name:** Suhothra
- **Project Role:** Full-Stack Developer 
