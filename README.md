# ALGORA — Your AI Art Portal

A sophisticated, interactive web application showcasing the fusion of art and algorithms. Built with Next.js and advanced animation libraries, ALGORA presents AI-generated artwork in a visually stunning, interactive format.

![ALGORA Preview](https://via.placeholder.com/800x400/1a1a1a/ffffff?text=ALGORA+AI+Art+Portal)

## 🎨 Overview

ALGORA is an immersive AI art gallery that demonstrates the intersection of technology and creativity. The application features:

- **Interactive Art Gallery** with AI-generated masterpieces
- **Advanced Scroll Animations** powered by GSAP
- **Smooth Scrolling** with Lenis
- **Real-time Features** including live clock and music toggle
- **Responsive Design** optimized for all devices
- **Modern UI/UX** with sophisticated visual effects

### Featured Artworks
- Starlight Reverie Celestial
- The Infinite Eternity Flow  
- Aurora's Horizon Colors

## 🚀 Features

### Core Functionality
- **Hero Section** with dynamic text animations
- **Case Studies** with pinned image animations
- **Interactive Carousel** with clip-path transitions
- **Archive Page** for detailed artwork exploration
- **Geometric Background** with scroll-triggered animations
- **Progress Bar** for navigation tracking
- **Music Toggle** for ambient audio
- **Real-time Clock** in navigation

### Technical Features
- **Smooth Scrolling** with custom easing
- **Scroll-triggered Animations** using GSAP ScrollTrigger
- **Text Shuffle Effects** for dynamic typography
- **Marquee Components** for continuous text flow
- **Responsive Navigation** with smooth section transitions
- **Optimized Performance** with Next.js 15

## 🛠️ Tech Stack

- **Framework**: Next.js 15.1.5
- **Frontend**: React 18.2.0
- **Animations**: GSAP 3.12.7 + ScrollTrigger
- **Smooth Scrolling**: React Lenis 0.0.47
- **Styling**: CSS3 with custom animations
- **Icons**: React Icons 5.4.0
- **Text Effects**: Split-type 0.3.4
- **Audio**: Lottie Web 5.12.2

## 📋 Prerequisites

Before running this application, ensure you have:

- **Node.js** 18.0.0 or higher
- **npm** 9.0.0 or higher (or yarn/pnpm)
- **Git** for version control

## 🏃‍♂️ Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd algora
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Run Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

### 4. Open Your Browser

Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
algora/
├── public/                 # Static assets
│   ├── images/            # Image assets
│   │   ├── carousel/      # Carousel images
│   │   └── home/          # Home page images
│   ├── fonts/             # Custom fonts
│   ├── demoted.mp3        # Background music
│   └── geo-bg.svg         # Geometric background
├── src/
│   ├── app/               # Next.js app directory
│   │   ├── page.js        # Home page component
│   │   ├── layout.js      # Root layout
│   │   ├── globals.css    # Global styles
│   │   ├── home.css       # Home page styles
│   │   ├── carouselItems.js # Carousel data
│   │   └── archive/       # Archive page
│   └── components/        # Reusable components
│       ├── Navbar/        # Navigation component
│       ├── Footer/        # Footer component
│       ├── Marquee/       # Marquee text component
│       ├── ShuffleText/   # Text animation component
│       ├── ProgressBar/   # Progress indicator
│       ├── MusicToggle/   # Audio control
│       └── GeometricBackground/ # Animated background
├── package.json           # Dependencies and scripts
├── next.config.mjs        # Next.js configuration
└── jsconfig.json          # JavaScript configuration
```

## 🎯 Key Components

### Core Components

#### `Navbar`
- Real-time clock display
- Smooth navigation with Lenis
- Music toggle integration
- Responsive design

#### `ShuffleText`
- Dynamic text animation effects
- Configurable animation parameters
- Smooth character transitions

#### `Marquee`
- Continuous text scrolling
- Customizable speed and direction
- Responsive behavior

#### `GeometricBackground`
- Scroll-triggered animations
- 3D rotation effects
- Performance optimized

#### `ProgressBar`
- Scroll progress indicator
- Smooth animation updates
- Minimal performance impact

### Animation System

The application uses a sophisticated animation system built with GSAP:

```javascript
// Example: Scroll-triggered animation
ScrollTrigger.create({
  trigger: ".intro",
  start: "top bottom",
  end: "bottom top",
  scrub: 1,
  onUpdate: (self) => {
    const progress = self.progress;
    // Custom animation logic
  }
});
```

## 🚀 Deployment

### Local Production Build

```bash
# Build the application
npm run build

# Start production server
npm start
```

### Server Deployment

#### Option 1: Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository

#### Option 2: Traditional Server

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Upload files** to your server
   - Upload the entire project directory
   - Ensure Node.js is installed on the server

3. **Install dependencies on server**
   ```bash
   npm install --production
   ```

4. **Start the application**
   ```bash
   npm start
   ```

5. **Configure reverse proxy** (nginx example)
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

#### Option 3: Docker Deployment

1. **Create Dockerfile**
   ```dockerfile
   FROM node:18-alpine
   
   WORKDIR /app
   
   COPY package*.json ./
   RUN npm ci --only=production
   
   COPY . .
   RUN npm run build
   
   EXPOSE 3000
   
   CMD ["npm", "start"]
   ```

2. **Build and run**
   ```bash
   docker build -t algora .
   docker run -p 3000:3000 algora
   ```

## 🔧 Configuration

### Environment Variables

Create a `.env.local` file for local development:

```env
# Add any environment variables here
NEXT_PUBLIC_APP_NAME=ALGORA
```

### Next.js Configuration

The application uses the default Next.js configuration. Customize `next.config.mjs` if needed:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Custom configuration options
};

export default nextConfig;
```

## 📱 Browser Support

- **Chrome** 90+
- **Firefox** 88+
- **Safari** 14+
- **Edge** 90+

## 🎵 Audio Features

The application includes background music functionality:

- **File**: `public/demoted.mp3`
- **Control**: MusicToggle component
- **Auto-play**: Disabled (user interaction required)

## 🎨 Customization

### Adding New Artworks

1. **Add images** to `public/images/carousel/`
2. **Update** `src/app/carouselItems.js`:

```javascript
export const carouselItems = [
  {
    id: "104",
    title: "Your New Artwork",
    bg: "/images/carousel/your-image.jpeg",
    main: "/images/carousel/your-image.jpeg",
    url: "/archive",
  },
  // ... existing items
];
```

### Modifying Animations

1. **GSAP animations** are in `src/app/page.js`
2. **CSS animations** are in respective `.css` files
3. **Component animations** are in individual component files

### Styling Changes

- **Global styles**: `src/app/globals.css`
- **Home page styles**: `src/app/home.css`
- **Archive styles**: `src/app/archive/archive.css`
- **Component styles**: Respective component directories

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure GSAP is properly imported
   - Check browser console for errors
   - Verify ScrollTrigger is registered

2. **Smooth scrolling issues**
   - Check if Lenis is properly initialized
   - Verify scroll container setup

3. **Build errors**
   - Clear `.next` directory: `rm -rf .next`
   - Reinstall dependencies: `npm install`
   - Check Node.js version compatibility

4. **Performance issues**
   - Optimize images
   - Check for memory leaks in animations
   - Use React DevTools for component profiling

### Development Tips

- Use **React DevTools** for debugging
- Monitor **Performance** tab in browser dev tools
- Check **Console** for GSAP warnings
- Test on **different devices** for responsiveness

## 📄 License

This project is part of CGMWT JAN 2025 by Codegrid.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support and questions:
- Check the troubleshooting section
. Review the code comments
- Open an issue on the repository

---

**Built with ❤️ using Next.js and GSAP**
