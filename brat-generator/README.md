# Brat Generator - Offline Edition

A fully offline brat generator inspired by bratgenerator.com with enhanced customization options.

## Features

- **Custom Text**: Enter any text you want
- **Blur Control**: Adjust blur level from 0-50px with a smooth slider
- **Color Customization**:
  - Choose any background color
  - Choose any text color
- **Preset Themes**: Quick access to popular color combinations
  - Classic Brat (lime green background, black text)
  - Dark Brat (black background, lime green text)
  - Pink, Blue, Orange, Purple themes
- **4K Export**: Download your creation as a 4096x4096px PNG (1:1 aspect ratio)
- **Fully Offline**: No internet connection required, works completely in your browser

## Usage

1. Open `index.html` in any modern web browser
2. Enter your text in the text input field
3. Adjust the blur level using the slider
4. Choose your colors using the color pickers or preset buttons
5. Click "Download 4K PNG (1:1)" to save your image

## Technical Details

- Resolution: 4096 x 4096 pixels (4K 1:1)
- Format: PNG with transparency support
- Canvas-based rendering for high-quality output
- Responsive design for mobile and desktop
- No external dependencies required

## Browser Compatibility

Works in all modern browsers that support:
- HTML5 Canvas
- CSS3
- JavaScript ES6

Tested on:
- Chrome/Edge
- Firefox
- Safari

## File Structure

```
brat-generator/
├── index.html    # Main application file (standalone)
└── README.md     # This file
```

## How It Works

The application uses HTML5 Canvas to render your text at 4K resolution (4096x4096px). The preview shows a real-time representation with the blur effect applied via CSS filters. When you download, the canvas renders the image at full 4K resolution with the blur effect applied for optimal quality.

## Customization

The blur effect on the download scales appropriately for 4K resolution. Text size automatically adjusts based on the length of your input to ensure it fits nicely within the canvas.

Enjoy creating your brat images!
