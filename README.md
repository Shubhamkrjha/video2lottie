# Video2Lottie Converter

A browser-based tool to convert video files into Lottie animations. This tool runs entirely in browser - no server-side processing required, ensuring data remains private.

## Features

- **Video to Lottie Generator**: Convert video files (MP4, WebM, MOV, AVI) into Lottie JSON animations
- **Lottie Previewer**: Preview and inspect existing Lottie animation files
- **Customizable Parameters**: Control width, height, frame rate, quality, and more
- **Dark Mode Support**: Switch between light and dark themes
- **Privacy-Focused**: All processing happens locally in your browser
- **No Installation Required**: Works directly in modern web browsers

## Usage

### Video to Lottie Generator

1. Open `https://shubhamkrjha.github.io/video2lottie/` in your web browser
2. Select "Video To Lottie Generator" mode
3. Upload your video file (max 50MB)
4. Adjust conversion settings:
   - Width & Height (pixels)
   - Frame Rate (FPS)
   - Start & End Time
   - Quality (0.1 - 1.0)
   - Loop Animation option
5. Click "Generate Lottie" and wait for processing
6. Preview the animation
7. Download the generated Lottie JSON file

### Lottie Previewer

1. Open `https://shubhamkrjha.github.io/video2lottie/` in your web browser
2. Select "Lottie Previewer" mode
3. Upload a Lottie JSON file
4. Choose playback mode:
   - **Auto Play Mode**: Continuous animation playback
   - **Frame by Frame Mode**: Manual frame navigation
5. View animation details (size, duration, frame count)

## File Structure

```
video2lottie-appscript/
├── index.html          # Main application file
├── faq.html           # FAQ 
└── README.md          # This file
```

## Technical Details

### Supported Video Formats
- MP4
- WebM
- MOV
- AVI

### File Size Limits
- Maximum video file size: 50MB

### How It Works

This converter extracts frames from your video file using browser APIs and converts them into a Lottie-compatible JSON format:

1. **Frame Extraction**: Captures individual frames from video at specified intervals
2. **Image Processing**: Converts each frame to optimized JPEG format
3. **JSON Generation**: Creates a Lottie-compatible JSON structure with frame sequences
4. **Animation Package**: Combines all frames into a single downloadable file

### Important Note

Traditional Lottie files are vector-based animations (from After Effects + Bodymovin) that are highly optimized and resolution-independent. This tool generates **raster-based Lottie animations** by storing video frames as embedded images, which results in:

- ✅ Easy conversion from real video footage
- ✅ Support for complex scenes and real footage
- ❌ Larger file sizes compared to vector Lottie
- ❌ Fixed resolution (not infinitely scalable)

## Browser Compatibility

This tool works best in modern browsers:
- Chrome
- Firefox
- Safari

**Note**: Mobile browsers are not supported. Please use a desktop browser.

## Privacy

All video processing happens entirely in your browser. No data is uploaded to any server, ensuring complete privacy of your video content.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

---

