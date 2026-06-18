# Eye-Tracking Shooting Game

An interactive web-based eye-tracking shooting game designed for visually impaired students using eye control training. Built with HTML, JavaScript, and CSS, powered by Google MediaPipe for real-time eye tracking.

## Features

- **Real-time Eye Tracking**: Uses Google MediaPipe to track iris position and gaze direction
- **Live Webcam Feed**: Displays camera input as game background with overlay elements
- **Webcam Configuration**: Select from multiple cameras with orientation correction options
- **Calibration System**: Maps iris coordinates to screen space for accurate aiming
- **Multiple Game Modes**: Free Play, Time Attack, and Survival Mode
- **Difficulty Levels**: Easy, Medium, and Hard with scaling parameters
- **Accessibility**: Designed specifically for visually impaired users with customizable UI
- **Settings Management**: Persistent storage of calibration and user preferences

## Project Structure

```
eye-tracking-game/
├── index.html              # Main entry point
├── css/
│   ├── styles.css          # Main stylesheet
│   ├── responsive.css      # Mobile/tablet support
│   └── accessibility.css   # Accessibility utilities
├── js/
│   ├── main.js             # App initialization & state
│   ├── mediapiped.js       # Eye tracking logic
│   ├── camera.js           # Camera/video management
│   ├── calibration.js      # Calibration system
│   ├── game.js             # Game mechanics & loop
│   ├── ui.js               # UI/menu management
│   ├── settings.js         # Settings storage & retrieval
│   └── utils.js            # Helper functions
├── assets/
│   └── sounds/             # Audio effects (optional)
└── lib/
    └── mediapipe/          # MediaPipe libraries
```

## Requirements

- Modern web browser with WebGL support
- Webcam/camera device
- Chrome, Firefox, Safari, or Edge (latest versions recommended)

## Quick Start

1. Open `index.html` in a web browser
2. Grant camera permissions when prompted
3. (Optional) Run calibration from settings for better accuracy
4. Select difficulty level and game mode
5. Look at targets and blink to shoot

## Webcam Configuration

### Camera Selection
- Choose from available cameras in your device
- Multi-camera support for devices with front/rear cameras

### View Correction
- **Horizontal Flip**: Correct left-right mirror effect
- **Vertical Flip**: Handle upside-down feeds
- **Rotation**: 0°, 90°, 180°, 270° options
- **Live Preview**: Test corrections before gameplay

## Calibration

The calibration system maps your iris position to screen coordinates:

1. Access **Calibration** from Settings
2. Follow on-screen calibration points
3. Look at each point and blink when ready
4. System saves calibration data automatically
5. Reload last calibration or clear if needed

## Game Modes

### Free Play
- Unlimited time gameplay
- Focus on accuracy and reaction time

### Time Attack
- 60 or 120 second rounds
- Compete for high scores

### Survival Mode
- Targets move increasingly faster
- Test endurance and eye control

## Difficulty Levels

| Level | Target Size | Speed | Points | Challenge |
|-------|-------------|-------|--------|-----------|
| Easy | Large (60px) | Slow (50px/s) | 100 | Beginner friendly |
| Medium | Medium (40px) | Normal (100px/s) | 150 | Standard gameplay |
| Hard | Small (25px) | Fast (150px/s) | 250 | Expert challenge |

## Accessibility Features

- High contrast mode for low-vision users
- Scalable text and UI elements (12pt-24pt)
- Audio cues for feedback
- Screen reader compatible
- Keyboard fallback controls
- Customizable color schemes

## Technical Details

### Eye Tracking
- Uses Google MediaPipe Face Detection and Eye Tracking
- Real-time iris position detection
- Blink detection for shooting mechanism
- Configurable confidence threshold

### Performance
- 30+ FPS gameplay
- Optimized canvas rendering
- Asynchronous MediaPipe inference
- Mobile device support

### Data Storage
- LocalStorage for calibration data
- User settings persistence
- Game statistics tracking

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Development

### Prerequisites
- Node.js (optional, for local server)
- Code editor (VS Code, Sublime, etc.)

### Running Locally
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Then visit http://localhost:8000
```

## Known Limitations

- Requires modern WebGL-capable browser
- Webcam access required (HTTPS recommended for production)
- Performance varies with camera quality
- Blink detection may be affected by lighting conditions
- Best used in well-lit environments

## Future Enhancements

- Multiplayer support via WebRTC
- Advanced difficulty progression
- Integration with external eye-tracking hardware
- VR/AR mode support
- Data export for trainers
- Additional mini-games

## Contributing

Contributions are welcome! Please:

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## License

MIT License - Feel free to use and modify for educational purposes

## Support

For issues or questions:
- Open a GitHub issue
- Check existing documentation
- Review the technical specification in `/docs/DESIGN_SPEC.md`

## Acknowledgments

- Built with [Google MediaPipe](https://mediapipe.dev/)
- Designed for accessible eye control training
- Created for students with visual impairments

---

**Last Updated**: June 18, 2026
