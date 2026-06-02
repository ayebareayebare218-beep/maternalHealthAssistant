# Maternal Health Assistant (HIT 2026)

### Project Overview
This project is an offline AI-powered voice assistant designed to improve maternal health education among illiterate mothers in rural Mbarara, Uganda.

### Research Summary 
The Android application will collect **vocal descriptions of symptoms (e.gheadache", "dizziness") and clinical history** from the user, which are converted to text for processing. The TensorFlow Lite Machine Learning model will then output a **specific prediction of the mother's risk level (categorized as Low Risk, Mid Risk, or High Risk)**. To ensure this is effective in a rural clinical setting, we will **evaluate the system by measuring the inference latency using the Android Profiler** to ensure the model responds quickly without an internet connection.

### Technical Implementation
- **UI:** Designed for accessibility with large touch targets.
- **AI:** Edge-based TensorFlow Lite model for offline inference.
- **Security:** Patient data is handled via the PatientEncrypter class (AES-256).