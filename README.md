# AI-Assisted Fitness Tracking and AR Feedback System

This repository contains all components of the full system, including AI-based exercise form analysis, augmented reality visualization, inter-device communication, and embedded firmware for the wearable fitness tracker.

---

## 📁 1. Repository Structure

* **`ai/`**
    * Ultra96-based AI inference code.
    * *Includes:*
        * Pose estimation and form analysis
        * Pre-/post-processing pipelines
        * Model utilities and supporting scripts

* **`AR/`**
    * Browser-based Augmented Reality (AR) web application.
    * *Includes:*
        * AR interface and overlays
        * Form correctness visualization
        * Health metric HUD
        * Networking to receive relay data

* **`comms/`**
    * Communication middleware running on the relay laptop.
    * *Handles:*
        * WebSocket/TCP communication
        * Data routing between AI, AR, and the wearable
        * Synchronization and message formatting

* **`hardware/`**
    * Embedded firmware and sensor code for the ESP32 fitness tracker.
    * *Subfolders:*
        * **`deprecated/`**
            * Old sensor test code and prototypes.
        * **`FitnessTracker/`**
            * Final production firmware for the ESP32, including:
                * MAX30102 heart rate sensing
                * MPU6050 motion + rep counting
                * SSD1306 OLED display
                * MAX17043 fuel gauge
                * BLE data transmission

---

## ⚙️ 2. System Overview

The project comprises four main subsystems:

1.  **Wearable Hardware**
    * ESP32-based wrist-mounted device measuring:
        * Heart rate
        * Motion (rep counting)
        * Battery state (via MAX17043)
    * Sends telemetry wirelessly to the relay laptop via BLE.

2.  **AI Module (Ultra96)**
    * Processes live video feed
    * Performs pose estimation
    * Detects exercise form correctness
    * Sends pose landmarks / form data to the relay

3.  **Communications Layer**
    * Relay laptop runs the communication scripts:
        * Receives data from AI and wearable
        * Synchronizes time-stamped data streams
        * Forwards combined stream to AR application

4.  **AR Web Application**
    * Displays real-time heart rate, reps, battery status
    * Overlays form analytics on video feed with skeletal pose tracking
    * Provides posture correctness indicators and form feedback
    * Real-time performance metrics (heart rate, rep count, exercise type, duration)
    * Multi-camera support with side view for enhanced form analysis
    * WebSocket relay connection for synchronized data streams
    * Offers summary and visualization tools

---

## 🚀 3. Usage Notes

* AI code must be executed on the Ultra96 environment.
* AR application runs in the browser on the user's phone.
* Comms scripts run on the relay laptop and must be active for full-system operation.
* ESP32 firmware is in `hardware/FitnessTracker` and should be flashed directly.
* The `hardware/deprecated` folder is not part of the final build.
* **All data displayed in the AR app comes directly from the relay server** - no dummy or simulated data is generated locally.
* AI feedback is sent as "Good Form" or "Bad Form" strings from the server.

---

## 📱 4. AR Application Setup & Launch Guide

The AR application provides real-time fitness tracking with augmented reality overlays. The interface displays real-time data from the relay server with no dummy or simulated data.

![AR Application Main Interface](images/main.png)

*Main AR application interface showing real-time workout tracking with pose skeleton overlay*

### Interface Components

- **Performance Metrics Panel** (Top Left): Real-time heart rate (BPM), rep count, exercise type, and workout duration - all data from server
- **Posture Feedback Panel** (Middle Left): Real-time form analysis displaying "Good Form" or "Bad Form" based on AI analysis from server
- **Pose Skeleton Overlay**: Green skeletal model tracking body joints (shoulders, elbows, wrists, hips, knees, ankles) with highlighted key points
- **Connection Status Panel** (Bottom Left): Main camera, side camera, and relay server connection indicators with Room ID and Relay URL
- **Side View Window** (Top Right): Alternative camera angle with simplified pose visualization for enhanced form analysis
- **Relay Settings**: Configuration panel for WebSocket connection and proxy/tunnel setup

### Prerequisites

- Node.js (v16 or higher)
- Python 3.8+ (for relay server)
- npm or yarn package manager
- Webcam/camera access permissions
- Modern browser with WebRTC support (Chrome, Firefox, Edge)

### Step-by-Step Setup

#### Step 1: Install Dependencies

```bash
cd AR/Vite-app
npm install
```

#### Step 2: Start the Relay Server

The relay server handles communication between the AI module, wearable device, and AR application.

**For Testing (Fake Server with Terminal Commands):**

```bash
cd AR/Vite-app
python fake-server.py --no-ssl
```

This starts a fake server for testing with interactive terminal commands. Use commands like:
- `list` - List connected devices
- `select 1 squats` - Select exercise
- `start 1` - Start workout
- `feedback good` - Send "Good Form" feedback
- `feedback bad` - Send "Bad Form" feedback
- `stop 1` - Stop workout

**For Production (Real Server with Firebase/ngrok):**

**Option A: With SSL (Recommended for Production)**

```bash
cd AR/Vite-app
python visualizer_server_firebase.py
```

This starts the server on `wss://localhost:8080` (secure WebSocket).

**Option B: Without SSL (For Local Development)**

```bash
cd AR/Vite-app
python visualizer_server_firebase.py --no-ssl
```

This starts the server on `ws://localhost:8080` (plain WebSocket).

**Option C: With ngrok (For Vercel HTTPS Deployment)**

1. Start the server in ngrok mode:
   ```bash
   cd AR/Vite-app
   python visualizer_server_firebase.py --ngrok
   ```

2. In a separate terminal, start ngrok:
   ```bash
   ngrok http 8080
   ```

3. Copy the HTTPS URL from ngrok (e.g., `https://abc123.ngrok.io`)
4. Convert to WebSocket URL: `wss://abc123.ngrok.io` (replace `https://` with `wss://`)

#### Step 3: Start the AR Application

**Option A: HTTP Mode (No SSL)**

```bash
cd AR/Vite-app
npm run dev
```

The app will be available at `http://localhost:3000`

**Option B: HTTPS Mode (Recommended for Camera Access)**

1. Generate SSL certificates (first time only):
   ```bash
   npm run generate-ssl
   ```

2. Start the development server with HTTPS:
   ```bash
   npm run dev:https
   ```

3. The app will be available at `https://localhost:3000`
4. Accept the browser security warning (self-signed certificate is safe for local development)

#### Step 4: Configure Relay Connection

![Relay Server Configuration](images/relay-server.png)

*Relay Node Configuration dialog for setting up WebSocket connection*

1. Open the AR application in your browser
2. Click on "RELAY SETTINGS" button (located at the bottom center of the interface)
3. In the Relay Node Configuration dialog:
   - **For Local Development (No SSL)**: 
     - WebSocket URL will auto-detect as `ws://YOUR_IP:8080`
     - Or manually enter: `ws://localhost:8080` (if accessing from same machine)
     - Leave Proxy/Tunnel URL empty
   - **For Local Development (With SSL)**:
     - WebSocket URL: `wss://YOUR_IP:8080` or `wss://localhost:8080`
     - Leave Proxy/Tunnel URL empty
   - **For Vercel Deployment (ngrok)**:
     - WebSocket URL: Can be left empty or use local server URL
     - **Proxy/Tunnel URL**: Enter the ngrok WebSocket URL (e.g., `wss://abc123.ngrok.io`)
     - The app will use this proxy to connect to your local server
4. Configure additional settings (optional):
   - Reconnect Interval (ms): Default 5000
   - Max Reconnect Attempts: Default 50
5. Click "SAVE CONFIGURATION"
6. Click "TEST CONNECTION" to verify connectivity
7. Status should show "Connected to Relay Node" in green

#### Step 5: Connect Side Camera (Optional)

1. On the main AR device, click "Connect Side Camera"
2. A Room ID will be generated and displayed
3. On the side camera device, open: `http://localhost:3000/side-camera.html` (or your deployed URL)
4. Enter the Room ID and click "Connect"
5. Allow camera permissions when prompted
6. The side camera stream will appear in the "Side View" panel

#### Step 6: Grant Camera Permissions

1. When the app loads, your browser will prompt for camera access
2. Click "Allow" to enable camera access
3. The main camera feed will start displaying with AR overlays

### Accessing from Mobile Device

1. Find your computer's IP address:
   - **Windows**: Run `ipconfig` and look for IPv4 Address
   - **macOS/Linux**: Run `ifconfig` or `ip addr`

2. On your mobile device, open:
   - HTTP: `http://YOUR_IP_ADDRESS:3000`
   - HTTPS: `https://YOUR_IP_ADDRESS:3000`

3. Accept the security warning (for self-signed certificates)
4. Grant camera permissions
5. Configure the relay server URL using your computer's IP (e.g., `ws://YOUR_IP:8080`)


### Data Flow & Server Communication

**Important:** The AR application displays **only real data from the relay server**. No dummy or simulated data is generated locally.

**Data Sources:**
- **Heart Rate**: From server `performance_metrics` messages
- **Rep Count**: From server `performance_metrics` messages
- **Workout Duration**: Calculated from server `performance_metrics` messages
- **Calories**: Calculated from server `performance_metrics` messages
- **AI Feedback**: From server `ai_feedback` messages (displays "Good Form" or "Bad Form")

**Testing with Fake Server:**
- Use `fake-server.py` for testing without the full system
- Fake server sends data in the same format as the real server
- Terminal commands allow manual control of metrics and feedback
- AI feedback is automatically sent every 3-5 seconds during active workouts

### Troubleshooting

**Camera not working:**
- Ensure you're using HTTPS (`https://`) for camera access
- Check browser permissions in settings
- Try a different browser

**Can't connect to relay server:**
- Verify the Python server is running
- Check the WebSocket URL in Relay Settings
- For Vercel: Ensure ngrok tunnel is active and URL is correct
- Check firewall settings (ports 3000 and 8080)

**No data being displayed:**
- Verify server is sending `performance_metrics` messages
- Check browser console for WebSocket connection status
- Ensure workout is started on the server side
- For fake server: Use `start 1` command to activate workout

**AI feedback not updating:**
- Verify server is sending `ai_feedback` messages
- Check that feedback contains "good" or "bad" in the feedback string
- For fake server: Use `feedback good` or `feedback bad` commands
- Ensure workout is active (feedback is only sent during active workouts)

**Side camera not connecting:**
- Verify both devices are on the same network
- Check that Room ID is correctly entered
- Ensure PeerJS server is accessible




For system setup or repository structure questions, please contact the project team.
