# MagnifyZoom

A lightweight jQuery plugin that creates an elegant magnifying glass effect for images, perfect for product galleries, photography portfolios, and any application requiring detailed image inspection.

## Description

MagnifyZoom is a customizable jQuery plugin that displays a magnifying glass overlay when hovering over images. The plugin shows a zoomed-in view of the original high-resolution image within a stylized circular or rounded lens that follows the cursor.

## Features

- Smooth magnifying glass effect that follows mouse movement
- Customizable magnifier dimensions (width and height)
- Adjustable border radius for different lens shapes (circular, rounded rectangle, etc.)
- Configurable fade animation speed
- Automatic calculation of zoom ratio based on original image dimensions
- Realistic glass effect with CSS box shadows
- Lightweight and easy to integrate
- jQuery plugin architecture for chainable calls

## Demo

The plugin displays a magnified view of the full-resolution image as you hover over the smaller displayed version, allowing users to see fine details without loading a separate page or modal.

## Tech Stack

- **JavaScript Library:** jQuery 1.12.0+
- **Styling:** CSS3
- **Pattern:** jQuery Plugin Architecture

## Requirements

- jQuery 1.12.0 or later
- Modern web browser with JavaScript enabled

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/MagnifyZoom_bmiles.git
   ```

2. Include jQuery in your HTML:
   ```html
   <script src="http://code.jquery.com/jquery-1.12.0.min.js"></script>
   ```

3. Include the plugin files:
   ```html
   <link href="css/styles.css" rel="stylesheet">
   <script src="js/jquery.magnifyZoom_bmiles.js"></script>
   ```

## Usage

### HTML Structure

```html
<div class="magnify">
    <!-- The magnifying glass overlay -->
    <div class="large"></div>

    <!-- The small/displayed image -->
    <img class="small" src="images/your-image.jpg" width="600">
</div>
```

### CSS Setup

Add the background image to the `.large` class in your CSS:

```css
.large {
    background: url('../images/your-image.jpg') no-repeat;
}
```

### JavaScript Initialization

```javascript
$(function() {
    // Basic usage with default options
    $('.magnify').magnifyZoom();

    // With custom options
    $('.magnify').magnifyZoom({
        width: 250,
        height: 150,
        cornerRounding: '40%',
        fadeSpeed: 200
    });
});
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `width` | Number | 300 | Width of the magnifying glass in pixels |
| `height` | Number | 300 | Height of the magnifying glass in pixels |
| `cornerRounding` | String | '50%' | Border radius (use '50%' for circle, lower values for rounded rectangle) |
| `fadeSpeed` | Number | 100 | Fade animation duration in milliseconds |

## Project Structure

```
MagnifyZoom_bmiles/
├── index.html                        # Demo page
├── css/
│   └── styles.css                   # Magnifier styling
├── js/
│   └── jquery.magnifyZoom_bmiles.js # jQuery plugin
├── images/
│   └── Galgenberg.jpg               # Sample high-resolution image
└── README.md
```

## How It Works

1. The plugin calculates the native dimensions of the original image
2. On mouse movement, it tracks the cursor position relative to the image container
3. The background position of the magnifier is calculated to show the corresponding zoomed area
4. The magnifier follows the cursor with a smooth fade effect

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- IE 11+

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is available for educational purposes.

## Author

Benjamin Miles
