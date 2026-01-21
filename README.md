# ♻️ smart waste segregation (ELP Project)

### 🎓 Project Submission
**Course:** ELP (Experiential Learning Project)  
**Topic:** Smart Waste Management using AI

---

## 📖 What is this?
This project is a web-based tool designed to help people segregate waste correctly at the source. 

Improper waste disposal is a huge problem for the environment. This tool uses Artificial Intelligence (Google Gemini) to see your trash through your camera and instantly tell you:
1.  What the object is.
2.  Which bin it belongs in** (Wet, Dry, E-Waste, Hazardous, etc.).
3.  Advice on how to dispose of it safely.

## 🚀 How it Works
When you show an item to the camera the app sends a snapshot to the Gemini Vision AI. The AI analyzes the image and classifies the item into one of these color-coded categories:
* 🟢 **Wet Waste** (Food scraps, biodegradable)
* 🔵 **Dry Waste** (Plastic, paper, metal)
* 🟠 **E-Waste** (Gadgets, wires)
* 🔴 **Hazardous Waste** (Batteries, chemicals, medical)
* 🟣 **Mixed Waste** (Items that cannot be separated)

## 🛠️ How to Use This Project

### Step 1: Get the Code
Download the `index.html` file from this repository.

### Step 2: Get an API Key (Required)
This project requires a specialized "key" to talk to the AI brain.
1.  Go to [Google AI Studio](https://aistudio.google.com/app/apikey).
2.  Click **"Create API Key"**.
3.  Copy the key string.

### Step 3: Configure the Code
1.  Open the `index.html` file in any text editor (like Notepad, VS Code, or TextEdit).
2.  Scroll down to Line 88 where you see:
    ```javascript
    const apiKey = ""; // add your api key here
    ```
3.  Paste your key inside the quotes like this:
    ```javascript
    const apiKey = "AIzaSyD_YOUR_KEY_HERE_12345";
    ```
4.  Save the file.

### Step 4: Run It
1.  Double-click `index.html` to open it in your web browser (Chrome or Edge recommended).
2.  Click **"Start Camera"** and allow camera permissions.
3.  Hold a piece of trash in front of the camera and click **"Capture & Classify"**.

---

## 💻 Technologies Used
* **HTML5 & JavaScript:** For the user interface and logic.
* **Tailwind CSS:** For styling and the color-coded theme.
* **Google Gemini 2.0 Flash:** The AI model used for image recognition.

---

## ⚠️ Note for Users
* **Browser Security:** This app requires camera access. It works best on `localhost` or via a secure HTTPS connection. If you open it directly as a file (`file://`), some browsers might block the camera.
* **Privacy:** Images are sent to the Google API for analysis and are not stored permanently by this application.

---

## Note 
* this project made using gemini
  
--

*Created by N.k.Srikanth Reddy for the ELP Class Project.*
