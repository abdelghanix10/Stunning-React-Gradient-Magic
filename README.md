# Stunning React Gradient Magic

A mesmerizing React application featuring dynamic shader gradients and animated testimonial cards. Built with modern web technologies to showcase stunning visual effects using Three.js and custom shaders.

## ✨ Features

- **Shader Gradients**: Beautiful, animated 3D gradients powered by @shadergradient/react
- **Testimonial Cards**: Glassmorphism-style cards with user testimonials
- **Smooth Animations**: Marquee scrolling for continuous testimonial display
- **Responsive Design**: Optimized for various screen sizes
- **Modern UI**: Clean, futuristic design with backdrop blur effects

## 🛠️ Tech Stack

- **React 19** - Latest React with modern hooks and features
- **Vite** - Fast build tool and development server
- **Three.js** - 3D graphics library
- **@react-three/fiber** - React renderer for Three.js
- **@shadergradient/react** - Shader-based gradient effects
- **Tailwind CSS** - Utility-first CSS framework
- **React Fast Marquee** - Smooth scrolling animations

## 🚀 Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd stunning-react-gradient-magic
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) in your browser to see the app.

### Build for Production

```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## 📁 Project Structure

```
src/
├── App.jsx          # Main application component
├── main.jsx         # Application entry point
├── index.css        # Global styles
├── components/
│   └── Card.jsx     # Testimonial card component
└── assets/          # Static assets
```

## 🎨 Customization

The gradient effects can be customized by modifying the `ShaderGradient` component props in `App.jsx`. Refer to the [@shadergradient/react documentation](https://github.com/shadergradient/react) for available options.

## 📄 License

This project is private and for demonstration purposes.
