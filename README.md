# 🎨 3D Art Gallery

An interactive 3D virtual art gallery built with Three.js and Cannon.js. Explore a beautifully lit gallery space and customize the artwork with your own images.

![3D Art Gallery Screenshot](./screenshot.png)

## ✨ Features

- **Immersive 3D Environment**: Navigate through a fully 3D art gallery with realistic lighting
- **Physics-Based Movement**: Walk around with realistic physics using Cannon.js
- **First-Person Controls**: WASD movement and mouse look controls
- **Customizable Artwork**: Replace any artwork with your own images (JPG, PNG, WebP)
- **12 Artwork Slots**: 3 artworks on each of the 4 walls
- **Realistic Lighting**: Spotlights illuminate each artwork individually
- **Responsive Gallery**: Artworks automatically scale to maintain aspect ratio

## 🎮 Controls

- **W/A/S/D**: Move forward/left/backward/right
- **Mouse**: Look around
- **Space**: Jump
- **ESC**: Open artwork management panel to upload custom images

## 🚀 Quick Start

### View Online

The gallery can be deployed to GitHub Pages. Once deployed, it will be available at:
`https://[your-username].github.io/3d-art-gallery/`

### Run Locally

1. Clone the repository:
```bash
git clone https://github.com/aldoyh/3d-art-gallery.git
cd 3d-art-gallery
```

2. Open `index.html` in a modern web browser (Chrome, Firefox, Edge, Safari)

That's it! No build process or dependencies required.

## 🖼️ Customizing Artwork

1. Press **ESC** to open the artwork management panel
2. Select any artwork slot (organized by wall: North, South, East, West)
3. Click "📁 Upload New Image" to choose an image from your computer
4. Your image will immediately appear in the 3D gallery
5. Click "↺ Reset to Original" to restore the default artwork

**Supported Formats**: JPG, PNG, WebP (max 10MB)

## 🏗️ Technical Details

### Built With

- **Three.js** (r128): 3D rendering engine
- **Cannon.js** (0.6.2): Physics engine for collision detection and movement
- **Vanilla JavaScript**: No framework dependencies
- **HTML5 Canvas**: WebGL-based rendering

### Gallery Specifications

- **Hall Size**: 20m × 20m square gallery
- **Wall Height**: 6m (doubled from base)
- **Lighting**: Multiple spotlights per wall + ambient lighting
- **Floor**: Realistic wood texture with high-resolution tiling
- **Artwork**: Dynamic sizing based on image aspect ratio
- **Physics**: Realistic gravity, collision detection, and player movement

### File Structure

```
3d-art-gallery/
├── index.html          # Main HTML file
├── main.js            # Three.js 3D gallery logic and controls
├── style.css          # Styling for UI and management panel
├── images/            # Default artwork images (12 images)
│   ├── artwork1.jpg
│   ├── artwork2.jpg
│   └── ...
├── public/            # Additional assets
└── README.md          # This file
```

## 🎨 Gallery Layout

The gallery features 4 walls with 3 artworks each:

- **North Wall (Back)**: Artworks 1-3
- **South Wall (Front)**: Artworks 4-6
- **East Wall (Right)**: Artworks 7-9
- **West Wall (Left)**: Artworks 10-12

Each artwork is illuminated by dedicated spotlights for optimal viewing.

## 🌐 Deployment

The gallery is automatically deployed to GitHub Pages using GitHub Actions. Any push to the `main` branch triggers a new deployment.

### Manual Deployment

1. Enable GitHub Pages in repository settings
2. Select "Deploy from a branch"
3. Choose the branch containing your code
4. The site will be live at `https://[your-username].github.io/3d-art-gallery/`

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Add new features
- Improve the lighting or physics
- Add new default artwork
- Enhance the UI/UX
- Fix bugs

## 📝 License

This project is open source and available for educational and personal use.

## 🙏 Acknowledgments

- Three.js community for excellent documentation
- Cannon.js for the physics engine
- PolyHaven for high-quality textures

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Enjoy exploring your virtual art gallery!** 🎨✨
