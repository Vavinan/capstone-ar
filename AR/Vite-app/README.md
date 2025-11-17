# AR-Gym

A modern Vite-based AR Fitness Tracker application with PeerJS support for side camera connections and WebSocket proxy support for connecting to local servers from Vercel deployments.

## 🎯 Application Overview

The AR Fitness Tracker provides real-time exercise monitoring with augmented reality overlays. **All data displayed comes directly from the relay server** - no dummy or simulated data is generated locally.

![AR Application Main Interface](../../images/main.png)

*Main AR application interface showing real-time workout tracking with pose skeleton overlay*

### Interface Components

- **Performance Metrics Panel** (Top Left): Displays real-time heart rate (BPM), rep count, exercise type (e.g., Squats), and workout duration - **all data from server**
- **Posture Feedback Panel** (Middle Left): Shows real-time form analysis displaying **"Good Form" or "Bad Form"** based on AI analysis from server
- **Connection Status Panel** (Bottom Left): Monitors Main Camera, Side Camera, and Relay Server connections with Room ID and Relay URL display
- **Pose Skeleton Overlay**: Green skeletal model with circular nodes tracking body joints (shoulders, elbows, wrists, hips, knees, ankles) with highlighted key points in red
- **Side View Window** (Top Right): Alternative camera angle with simplified pose visualization for enhanced form analysis
- **Relay Settings**: Configuration dialog for WebSocket connection, proxy/tunnel setup, reconnect intervals, and connection testing

## Features

- ✅ Vite-based modern build system
- ✅ PeerJS integration for side camera WebRTC connections
- ✅ WebSocket proxy/tunnel support for local server connections
- ✅ Real-time pose detection and feedback
- ✅ Performance metrics tracking (heart rate, reps, duration) - **all from server**
- ✅ AI feedback display ("Good Form" or "Bad Form") - **only from server**
- ✅ Multi-camera support with side view
- ✅ Responsive mobile and desktop UI
- ✅ SSL/HTTPS support for secure camera access
- ✅ **No dummy data** - all metrics and feedback come directly from relay server

## 🚀 Step-by-Step Setup & Launch Guide

### Prerequisites

- Node.js (v16 or higher)
- Python 3.8+ (for relay server)
- npm or yarn package manager
- Webcam/camera access permissions
- Modern browser with WebRTC support (Chrome, Firefox, Edge)

### Step 1: Install Dependencies

```bash
npm install
```

### Step 2: Start the Relay Server

The relay server handles communication between the AI module, wearable device, and AR application. You can use either the real server (`visualizer_server_firebase.py`) or the fake server (`fake-server.py`) for testing.

**Note:** For testing and development, you can use `fake-server.py` which provides terminal commands to control fake data and test the AR app without the full system setup.

#### Option A: Fake Server (For Testing)

```bash
python fake-server.py --no-ssl
```

This starts a fake server with interactive terminal commands for testing. The server will:
- Send fake performance metrics (heart rate, reps, duration)
- Send AI feedback automatically during active workouts (every 3-5 seconds)
- Allow manual control via terminal commands

**Terminal Commands:**
- `list` - List connected devices
- `select 1 squats` - Select exercise (1=Hr Only, 2=lateral-raises, 3=squats, 4=bicep-curls)
- `start 1` - Start workout
- `stop 1` - Stop workout
- `feedback good` - Send "Good Form" feedback
- `feedback bad` - Send "Bad Form" feedback
- `exercise 3` - Set exercise type (1-4)
- `heartrate 85` - Set fake heart rate (40-200 bpm)
- `reps 10` - Set fake rep count
- `help` - Show all commands

#### Option B: Real Server with SSL (Recommended for Production)

```bash
python visualizer_server_firebase.py
```

This starts the server on `wss://localhost:8080` (secure WebSocket).

**Output:**
```
🚀 Fitness Relay Server (WSS - Secure)
✓ Server started on wss://0.0.0.0:8080
📡 SERVER IP ADDRESS: YOUR_IP
🔗 Connection URL for AR app: wss://YOUR_IP:8080
```

#### Option C: Real Server without SSL (For Local Development)

```bash
python visualizer_server_firebase.py --no-ssl
```

This starts the server on `ws://localhost:8080` (plain WebSocket).

**Output:**
```
🚀 Fitness Relay Server (WS - Non-Secure)
✓ Server started on ws://0.0.0.0:8080
📡 SERVER IP ADDRESS: YOUR_IP
🔗 Connection URL for AR app: ws://YOUR_IP:8080
```

#### Option D: Real Server with ngrok (For Vercel HTTPS Deployment)

1. **Start the server in ngrok mode:**
   ```bash
   python visualizer_server_firebase.py --ngrok
   ```
   This disables SSL on the server (ngrok handles HTTPS termination).

2. **In a separate terminal, start ngrok:**
   ```bash
   ngrok http 8080
   ```

3. **Copy the HTTPS URL from ngrok output:**
   ```
   Forwarding  https://abc123.ngrok.io -> http://localhost:8080
   ```

4. **Convert to WebSocket URL:**
   - Replace `https://` with `wss://`
   - Example: `wss://abc123.ngrok.io`
   - This is the URL you'll use in the AR app's Relay Settings

### Step 3: Start the AR Application

#### Option A: HTTP Mode (No SSL)

```bash
npm run dev
```

The app will be available at `http://localhost:3000`

**Note:** Some browsers may restrict camera access over HTTP. Use HTTPS if you encounter camera permission issues.

#### Option B: HTTPS Mode (Recommended for Camera Access)

1. **Generate SSL certificates (first time only):**
   ```bash
   npm run generate-ssl
   ```
   This creates self-signed certificates in the `ssl/` directory.

2. **Start the development server with HTTPS:**
   ```bash
   npm run dev:https
   ```

3. **The app will be available at `https://localhost:3000`**

4. **Accept the browser security warning:**
   - Your browser will show a security warning (self-signed certificate)
   - Click "Advanced" → "Proceed to localhost (unsafe)"
   - This is safe for local development

### Step 4: Configure Relay Connection

![Relay Server Configuration](../../images/relay-server.png)

*Relay Node Configuration dialog for setting up WebSocket connection*

1. **Open the AR application** in your browser (`http://localhost:3000` or `https://localhost:3000`)

2. **Click on "RELAY SETTINGS" button** (located at the bottom center of the interface)

3. **In the Relay Node Configuration dialog:**

   **For Local Development (No SSL):**
   - WebSocket URL will auto-detect as `ws://YOUR_IP:8080`
   - Or manually enter: `ws://localhost:8080` (if accessing from same machine)
   - Leave Proxy/Tunnel URL empty

   **For Local Development (With SSL):**
   - WebSocket URL: `wss://YOUR_IP:8080` or `wss://localhost:8080`
   - Leave Proxy/Tunnel URL empty

   **For Vercel Deployment (ngrok):**
   - WebSocket URL: Can be left empty or use local server URL
   - **Proxy/Tunnel URL**: Enter the ngrok WebSocket URL (e.g., `wss://abc123.ngrok.io`)
   - The app will use this proxy to connect to your local server

4. **Configure additional settings (optional):**
   - Reconnect Interval (ms): Default 5000
   - Max Reconnect Attempts: Default 50

5. **Click "SAVE CONFIGURATION"**

6. **Click "TEST CONNECTION"** to verify connectivity

7. **Status should show "Connected to Relay Node"** in green

### Step 5: Connect Side Camera (Optional)

1. **On the main AR device:**
   - Click "Connect Side Camera" button
   - A Room ID will be generated and displayed in the Connection Status panel
   - The Room ID is automatically copied to clipboard

2. **On the side camera device:**
   - Open: `http://localhost:3000/side-camera.html` (or your deployed URL)
   - Enter the Room ID from the main device
   - Click "Connect"
   - Allow camera permissions when prompted

3. **The side camera stream will appear** in the "Side View" panel (top right)

### Step 6: Grant Camera Permissions

1. When the app loads, your browser will prompt for camera access
2. Click "Allow" to enable camera access
3. The main camera feed will start displaying with AR overlays
4. The pose skeleton will begin tracking your movements

### Step 7: Access from Mobile Device

1. **Find your computer's IP address:**
   - **Windows**: Run `ipconfig` and look for IPv4 Address
   - **macOS/Linux**: Run `ifconfig` or `ip addr`

2. **On your mobile device, open:**
   - HTTP: `http://YOUR_IP_ADDRESS:3000`
   - HTTPS: `https://YOUR_IP_ADDRESS:3000`

3. **Accept the security warning** (for self-signed certificates on HTTPS)

4. **Grant camera permissions** when prompted

5. **Configure the relay server URL:**
   - Open Relay Settings
   - Use your computer's IP (e.g., `ws://YOUR_IP:8080` for no-SSL, or `wss://YOUR_IP:8080` for SSL)

### Build for Production

```bash
npm run build
```

### Deploy to Vercel

1. **Build the application:**
   ```bash
   npm run build
   ```

2. **Deploy to Vercel:**
   ```bash
   npm install -g vercel
   vercel
   ```

3. **Set up ngrok tunnel** (see Step 2, Option C above)

4. **Configure the proxy URL** in the deployed app's Relay Settings

## 📋 Configuration Details

### Relay Server Connection Modes

The app supports three connection modes for the relay server:

#### Mode 1: Direct Connection (Local Development - No SSL)

**Server Command:**
```bash
python visualizer_server_firebase.py --no-ssl
```

**AR App Configuration:**
- WebSocket URL: `ws://localhost:8080` (same machine) or `ws://YOUR_IP:8080` (network)
- Proxy/Tunnel URL: Leave empty

**Use Case:** Quick local testing, same network access

#### Mode 2: Direct Connection (Local Development - With SSL)

**Server Command:**
```bash
python visualizer_server_firebase.py
```

**AR App Configuration:**
- WebSocket URL: `wss://localhost:8080` (same machine) or `wss://YOUR_IP:8080` (network)
- Proxy/Tunnel URL: Leave empty

**Use Case:** Secure local development, production-like setup

#### Mode 3: Proxy/Tunnel (Vercel HTTPS Deployment)

**Server Command:**
```bash
python visualizer_server_firebase.py --ngrok
```

**Tunnel Setup:**
```bash
ngrok http 8080
```

**AR App Configuration:**
- WebSocket URL: Can be left empty
- Proxy/Tunnel URL: `wss://abc123.ngrok.io` (from ngrok output)

**Use Case:** Production deployment on Vercel, remote access

### Relay Settings Dialog

![Relay Server Configuration](../../images/relay-server.png)

The Relay Node Configuration dialog includes:

- **Relay Node Communication**: Checkbox (Always Enabled)
- **WebSocket URL**: Auto-detected or manual entry
- **Proxy/Tunnel URL**: For Vercel deployments (ngrok, Cloudflare Tunnel, etc.)
- **Reconnect Interval (ms)**: How often to retry connection (default: 5000)
- **Max Reconnect Attempts**: Maximum retry count (default: 50)
- **Status**: Connection status indicator ("Connected to Relay Node" or "Disconnected from Relay Node")
- **Buttons**: SAVE CONFIGURATION, TEST CONNECTION, CLOSE

### Side Camera Connection (PeerJS)

1. **Main Device:**
   - Open the AR app
   - Click "Connect Side Camera"
   - Room ID is generated and displayed in Connection Status panel
   - Room ID is automatically copied to clipboard

2. **Side Camera Device:**
   - Navigate to `side-camera.html` (same URL as main app, but `/side-camera.html`)
   - Enter the Room ID
   - Click "Connect"
   - Grant camera permissions

3. **Connection Status:**
   - Side Camera status shows "Connected" in green when successful
   - Video stream appears in Side View panel (top right)
   - Can disconnect using "DISCONNECT SIDE CAMERA" button

## Project Structure

```
vite-ar-app/
├── src/
│   ├── js/
│   │   ├── relay-config.js      # Relay configuration management
│   │   ├── relay-connection.js   # WebSocket connection with proxy support
│   │   └── side-camera-manager.js # PeerJS side camera manager
│   ├── main.js                   # Main entry point
│   └── styles.css                # Application styles
├── index.html                    # Main HTML file
├── package.json                  # Dependencies
├── vite.config.js               # Vite configuration
└── vercel.json                   # Vercel deployment config
```

## Key Features

### WebSocket Proxy Support

The app supports connecting to local servers from Vercel deployments using:
- Proxy URL configuration
- Auto-detection for local development
- Fallback mechanisms

### PeerJS Integration

- Automatic peer ID generation
- Room-based connections
- Video and data channel support
- Automatic reconnection handling

## 🔧 Troubleshooting

### Connection Issues

#### Can't Connect to Relay Server

**Symptoms:**
- Status shows "Disconnected from Relay Node"
- No data received from server
- Connection errors in browser console

**Solutions:**
1. **Verify server is running:**
   ```bash
   # Check if Python server process is active
   # Look for server startup messages in terminal
   ```

2. **Check WebSocket URL:**
   - For no-SSL: Use `ws://` protocol
   - For SSL: Use `wss://` protocol
   - Verify IP address and port (default: 8080)
   - Test URL format: `ws://localhost:8080` or `wss://YOUR_IP:8080`

3. **For Vercel deployment:**
   - Ensure ngrok tunnel is running: `ngrok http 8080`
   - Verify proxy URL format: `wss://abc123.ngrok.io` (not `https://`)
   - Check ngrok dashboard for connection status

4. **Firewall settings:**
   - Ensure port 8080 is open
   - Check Windows Firewall or iptables rules
   - Verify server is binding to `0.0.0.0` (not just `127.0.0.1`)

#### Side Camera Not Connecting

**Symptoms:**
- Side Camera status shows "Disconnected"
- No video stream in Side View panel
- Connection timeout errors

**Solutions:**
1. **Network connectivity:**
   - Ensure both devices are on the same network
   - Check if devices can reach each other
   - Try pinging between devices

2. **PeerJS connectivity:**
   - Check browser console for PeerJS errors
   - Verify PeerJS server is accessible (default: peerjs.com)
   - Try refreshing both pages

3. **Room ID verification:**
   - Ensure Room ID is correctly entered (case-sensitive)
   - Copy Room ID directly from main device
   - Try generating a new Room ID

4. **Camera permissions:**
   - Grant camera access on side camera device
   - Check browser settings for camera permissions
   - Try a different browser

#### Proxy Connection Fails

**Symptoms:**
- ngrok tunnel shows connections but AR app can't connect
- "Connection refused" errors
- Timeout errors

**Solutions:**
1. **Verify tunnel is active:**
   ```bash
   # Check ngrok status
   # Visit http://localhost:4040 for ngrok web interface
   ```

2. **Check WebSocket URL format:**
   - Must use `wss://` (not `https://`)
   - Example: `wss://abc123.ngrok.io`
   - No trailing slash

3. **Server configuration:**
   - Ensure server is running with `--ngrok` flag
   - Verify server is listening on port 8080
   - Check server logs for connection attempts

4. **Network issues:**
   - Verify firewall allows ngrok connections
   - Check if corporate firewall blocks ngrok
   - Try using Cloudflare Tunnel as alternative

### Camera Issues

#### Camera Not Working

**Symptoms:**
- Camera permission denied
- Black screen instead of video feed
- "getUserMedia" errors

**Solutions:**
1. **Use HTTPS:**
   - Most browsers require HTTPS for camera access
   - Run: `npm run dev:https`
   - Access via `https://localhost:3000`

2. **Browser permissions:**
   - Check browser settings → Privacy → Camera
   - Clear site data and reload
   - Try a different browser (Chrome recommended)

3. **Certificate warnings:**
   - Accept self-signed certificate warning
   - Click "Advanced" → "Proceed anyway"
   - Safe for local development

### Performance Issues

#### Slow Pose Tracking

**Solutions:**
- Reduce video resolution in browser settings
- Close other applications using camera
- Use a more powerful device
- Check network latency for relay server

#### High CPU Usage

**Solutions:**
- Reduce video frame rate
- Disable side camera if not needed
- Close unnecessary browser tabs
- Check for background processes

## Data Flow & Architecture

### Server Communication

**All data displayed in the AR app comes directly from the relay server** - no dummy or simulated data is generated locally.

**Message Types:**
- `performance_metrics` - Heart rate, rep count, workout duration, calories (sent every 1 second)
- `ai_feedback` - Form feedback as "Good Form" or "Bad Form" (sent every 3-5 seconds during active workouts)
- `system_command` - Exercise selection, workout start/stop commands

**Data Sources:**
- **Heart Rate**: From server `performance_metrics.heartRate`
- **Rep Count**: From server `performance_metrics.repCount`
- **Workout Duration**: From server `performance_metrics.workoutDuration`
- **Calories**: From server `performance_metrics.caloriesBurned`
- **AI Feedback**: From server `ai_feedback.payload.feedback` (string: "Good Form", "Bad Form", or "Error")

### Testing with Fake Server

The `fake-server.py` provides a testing environment with:
- Interactive terminal commands for manual control
- Automatic fake data generation
- Same message format as production server
- Terminal commands: `list`, `select`, `start`, `stop`, `feedback`, `exercise`, `heartrate`, `reps`

## Development Notes

- The app uses ES modules
- PeerJS is used instead of Firebase for signaling
- WebSocket connections support both direct and proxy modes
- All configuration is stored in localStorage
- **No dummy data generation** - all metrics (heart rate, reps, duration, calories) come from server
- **AI feedback** is displayed as "Good Form" or "Bad Form" strings from server
- **Single source of truth** - `app.updateFeedbackFromServer()` is the only method that modifies feedback-status
- Suggestions list is set to "Not available" for future implementation
- Feedback status handles variations: "good", "Good", "Good Form", "bad", "Bad", "Bad Form" (case-insensitive)

## License

MIT

