# Traffic Flow Simulator Pro

A stunning, feature-rich traffic simulation with intelligent lane switching, built with modern web technologies. Features a professional dark mode design with Figma-level UX/UI.

![Traffic Simulator](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

### Core Simulation
- **Multi-Lane Highway**: 2-6 configurable lanes with realistic road rendering
- **Intelligent Lane Switching**: Vehicles automatically change lanes to optimize traffic flow
- **Multiple Vehicle Types**: Sedans, SUVs, Sports Cars, and Trucks with unique characteristics
- **Realistic Physics**: Smooth acceleration, deceleration, and collision avoidance
- **Dynamic Traffic Flow**: Adjustable spawn rates and simulation speeds

### Visual Design
- **Dark Mode Interface**: Professional dark theme with gradient accents
- **Glass Morphism**: Modern frosted glass UI panels
- **Neon Accents**: Cyan and purple gradient color scheme
- **Speed-Based Coloring**: Vehicles change color based on their speed
- **Turn Signals**: Animated indicators for lane changes
- **Speed Trails**: Visual motion blur effects for fast vehicles
- **Smooth Animations**: 60 FPS canvas rendering with optimized performance

### Interactive Controls
- **Simulation Speed**: Adjust from 0.1x to 3.0x
- **Spawn Rate**: Control traffic density (10-100%)
- **Lane Count**: Switch between 2-6 lanes dynamically
- **Visual Toggles**: Turn signals, trails, labels, and grid lines
- **Play/Pause**: Control simulation flow
- **Reset**: Clear all vehicles and restart

### Live Statistics Dashboard
- **Total Vehicles**: Current number of vehicles on the road
- **Average Speed**: Real-time speed calculation (km/h)
- **Lane Changes**: Lane switches per minute
- **Traffic Flow**: Vehicles passing per minute
- **Lane Usage**: Visual distribution across all lanes
- **Export Data**: Download statistics as JSON

### Advanced Features
- **4 Vehicle Types**:
  - 🚗 Sedan: 80-100 km/h, agile
  - 🚙 SUV: 70-90 km/h, moderate
  - 🏎️ Sports Car: 100-130 km/h, fastest
  - 🚚 Truck: 60-80 km/h, slowest
- **Collision Avoidance**: Vehicles maintain safe distances
- **Smart Lane Selection**: AI evaluates lane conditions before changing
- **Distance-Based Speed Adjustment**: Automatic slowdown when approaching vehicles
- **Visual Feedback**: Headlights, windows, and detailed vehicle rendering

## Running on Windows 11

### Method 1: Direct Browser Opening (Easiest)

1. **Locate the File**: Navigate to the folder containing `index.html`
2. **Double-Click**: Simply double-click `index.html`
3. **Browser Opens**: The simulation will open in your default browser
4. **Start Simulating**: The traffic simulation starts automatically!

### Method 2: Using a Local Web Server (Recommended for Best Performance)

#### Option A: Python (if installed)
```bash
# Navigate to the project folder
cd path\to\traffic

# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

#### Option B: Node.js (if installed)
```bash
# Install http-server globally
npm install -g http-server

# Navigate to the project folder
cd path\to\traffic

# Start server
http-server -p 8000

# Then open: http://localhost:8000
```

#### Option C: Visual Studio Code
1. Install the "Live Server" extension
2. Right-click `index.html`
3. Select "Open with Live Server"

### Method 3: Drag and Drop
1. Open your favorite browser (Chrome, Edge, Firefox)
2. Drag `index.html` into the browser window
3. The simulation will load immediately

## Browser Compatibility

✅ **Fully Supported:**
- Google Chrome (Recommended)
- Microsoft Edge
- Mozilla Firefox
- Opera
- Brave

⚠️ **Limited Support:**
- Safari (may have minor visual differences)
- Internet Explorer (not recommended)

## How to Use

### Basic Controls

1. **Play/Pause**: Click the pause button to freeze the simulation
2. **Reset**: Clear all vehicles and start fresh
3. **Speed Control**: Adjust how fast the simulation runs
4. **Spawn Rate**: Control how many vehicles appear
5. **Lane Count**: Change the number of highway lanes

### Visual Settings

Toggle these features on/off:
- **Turn Signals**: Show/hide lane change indicators
- **Speed Trails**: Motion blur effects
- **Speed Labels**: Display vehicle speeds
- **Grid Lines**: Road grid overlay

### Understanding the Statistics

- **Total Vehicles**: Current traffic count
- **Avg Speed**: Mean velocity of all vehicles
- **Lane Changes**: How often vehicles switch lanes
- **Traffic Flow**: Throughput measurement
- **Lane Usage**: Distribution bar charts

### Tips for Best Results

1. **Start with defaults** and adjust gradually
2. **High spawn rates** create realistic traffic jams
3. **More lanes** = smoother traffic flow
4. **Slow simulation speed** to observe lane-change logic
5. **Export statistics** to analyze traffic patterns

## Technical Details

### Architecture
- **Single-File Application**: Everything in one HTML file
- **No Dependencies**: Pure vanilla JavaScript
- **Canvas Rendering**: HTML5 Canvas for high performance
- **60 FPS Animation**: RequestAnimationFrame for smooth visuals
- **Responsive Design**: Adapts to different screen sizes

### Performance
- **Optimized Rendering**: Efficient draw calls
- **Smart Updates**: Only recalculate when needed
- **Trail Management**: Limited history to prevent memory leaks
- **Vehicle Pooling**: Efficient spawn/despawn system

### Lane Switching Algorithm
1. **Evaluate Current Lane**: Score based on nearby vehicles
2. **Check Adjacent Lanes**: Compare scores
3. **Safety Check**: Ensure lane change is safe
4. **Execute Change**: Smooth interpolated movement
5. **Signal Display**: Visual feedback during change

### Physics Model
- **Acceleration**: 20 km/h per second
- **Deceleration**: 30 km/h per second
- **Look-Ahead Distance**: 150 pixels
- **Safe Distance**: 80 pixels
- **Lane Change Duration**: ~0.5 seconds

## Keyboard Shortcuts

Currently, all controls are mouse/touch-based for maximum accessibility.

## Exporting Data

Click "Export Statistics" to download a JSON file containing:
- Current vehicle count
- Average speed
- Lane changes per minute
- Traffic flow rate
- Total vehicles spawned
- Current configuration settings

## Customization

Want to modify the simulation? All code is in `index.html`:

- **Colors**: Edit CSS variables in `:root`
- **Vehicle Types**: Modify `vehicleTypes` object
- **Physics**: Adjust values in `Vehicle.update()`
- **Lane Algorithm**: Customize `evaluateLane()` method
- **Canvas Size**: Change `canvasWidth` and `canvasHeight`

## Troubleshooting

### Simulation is slow
- Close other browser tabs
- Reduce spawn rate
- Disable trails and labels
- Use Chrome for best performance

### Vehicles not appearing
- Increase spawn rate
- Click reset and wait a few seconds
- Check if simulation is paused

### Lane changes too frequent
- This is realistic behavior!
- Vehicles optimize their path
- Lower traffic density to see more changes

### Canvas looks blurry
- Check browser zoom (should be 100%)
- Try a different browser
- Refresh the page

## Credits

Built with modern web technologies:
- HTML5 Canvas
- CSS3 with Glass Morphism
- Vanilla JavaScript (ES6+)
- RequestAnimationFrame API

## License

MIT License - Feel free to modify and distribute!

## Support

For issues or suggestions, please open an issue on the repository.

---

**Enjoy simulating traffic! 🚗💨**
