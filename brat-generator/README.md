# Brat Generator - Offline

A fully offline web application to create brat-style graphics inspired by Charli XCX's album art.

## Features

✨ **Custom Text** - Type any text you want
🎨 **Color Customization** - Choose custom background and text colors
🌫️ **Adjustable Blur** - Control blur level from 0-20px
📥 **4K Download** - Export as 4000x4000px PNG (1:1 aspect ratio)
🎯 **Preset Colors** - Quick color selection with preset buttons
💯 **Fully Offline** - No internet connection required
📱 **Responsive Design** - Works on desktop and mobile

## How to Use

### Opening the Application

1. **Option 1: Direct File Open**
   - Simply open `index.html` in any modern web browser
   - Double-click the file or right-click → Open With → Your Browser

2. **Option 2: Local Server** (Recommended)
   ```bash
   cd brat-generator
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser

### Using the Generator

1. **Enter Your Text**
   - Type your custom text in the "Your Text" field
   - The preview updates in real-time

2. **Adjust Blur Level**
   - Drag the blur slider to add blur effect (0-20px)
   - Perfect for that authentic brat aesthetic

3. **Choose Colors**
   - Click the color picker or use preset color buttons
   - Customize both background and text colors
   - Enter hex codes directly in the text field

4. **Download Your Image**
   - Click "DOWNLOAD 4K PNG (1:1)" button
   - Image downloads as 4000x4000px high-quality PNG
   - Perfect for social media, album art, or printing

## Default Colors

- **Background**: Lime Green (#8ACE00) - Classic brat color
- **Text**: Black (#000000)

## Preset Colors Included

### Background Presets
- Lime Green (#8ACE00)
- Black (#000000)
- Pink (#FF6B9D)
- Purple (#C084FC)
- Blue (#60A5FA)
- White (#FFFFFF)

### Text Presets
- Black (#000000)
- White (#FFFFFF)
- Lime Green (#8ACE00)
- Pink (#FF6B9D)
- Purple (#C084FC)
- Yellow (#FCD34D)

## Technical Details

- **Technology**: Pure HTML, CSS, and JavaScript (no dependencies)
- **Canvas API**: Used for high-quality image rendering
- **Export Format**: PNG
- **Export Resolution**: 4000x4000px (4K quality, 1:1 aspect ratio)
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)

## Tips

- Use blur for a softer, more artistic look
- White text on lime green background = classic brat style
- Experiment with different color combinations
- The preview shows exactly what will be downloaded
- Downloaded files are named `brat-[timestamp].png`

## File Structure

```
brat-generator/
├── index.html          # Complete standalone application
└── README.md          # This file
```

## No Installation Required

This is a completely self-contained application. No npm, no build process, no dependencies. Just open and use!

---

Made with 💚 for brat summer (and beyond)
