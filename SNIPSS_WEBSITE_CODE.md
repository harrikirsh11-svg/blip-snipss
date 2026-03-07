# Snipss Detailing Website - Complete Code

## Overview
This is a premium React + Tailwind CSS website for Snipss Detailing, a mobile car detailing service in Frome, UK. The site features a dark premium theme with electric blue accents, smooth animations, and a fully responsive design.

## Technology Stack
- **Frontend**: React 19 + TypeScript
- **Styling**: Tailwind CSS 4
- **Routing**: Wouter
- **UI Components**: shadcn/ui
- **Animations**: Framer Motion
- **Icons**: Lucide React

## Project Structure
```
snipss-detailing-react/
├── client/
│   ├── public/
│   │   ├── favicon.ico
│   │   └── snipss-logo-new.png (Your actual logo)
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.tsx
│   │   │   ├── Services.tsx
│   │   │   ├── About.tsx
│   │   │   ├── Contact.tsx
│   │   │   └── NotFound.tsx
│   │   ├── components/
│   │   │   ├── Navigation.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── ErrorBoundary.tsx
│   │   │   └── ui/
│   │   │       ├── button.tsx
│   │   │       ├── card.tsx
│   │   │       ├── input.tsx
│   │   │       ├── textarea.tsx
│   │   │       ├── sparkles.tsx (New particle animation)
│   │   │       └── shader-animation.tsx
│   │   ├── contexts/
│   │   │   └── ThemeContext.tsx
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   └── index.html
├── server/
│   └── index.ts
└── package.json
```

---

## Key Files

### 1. App.tsx - Main Router
```typescript
import { Toaster } from "@/components/ui/sonner";
import { TooltipProvider } from "@/components/ui/tooltip";
import NotFound from "@/pages/NotFound";
import { Route, Switch } from "wouter";
import ErrorBoundary from "./components/ErrorBoundary";
import { ThemeProvider } from "./contexts/ThemeContext";
import Home from "./pages/Home";
import Services from "./pages/Services";
import About from "./pages/About";
import Contact from "./pages/Contact";

function Router() {
  return (
    <Switch>
      <Route path={"/"} component={Home} />
      <Route path={"/services"} component={Services} />
      <Route path={"/about"} component={About} />
      <Route path={"/contact"} component={Contact} />
      <Route path={"/404"} component={NotFound} />
      <Route component={NotFound} />
    </Switch>
  );
}

function App() {
  return (
    <ErrorBoundary>
      <ThemeProvider defaultTheme="dark">
        <TooltipProvider>
          <Toaster />
          <Router />
        </TooltipProvider>
      </ThemeProvider>
    </ErrorBoundary>
  );
}

export default App;
```

### 2. Navigation.tsx - Header Navigation
```typescript
import { useState } from 'react';
import { Link } from 'wouter';
import { Menu, X } from 'lucide-react';
import { Button } from '@/components/ui/button';

export default function Navigation() {
  const [isOpen, setIsOpen] = useState(false);

  const navItems = [
    { label: 'Home', href: '/' },
    { label: 'Services', href: '/services' },
    { label: 'About', href: '/about' },
    { label: 'Contact', href: '/contact' },
  ];

  return (
    <nav className="sticky top-0 z-50 glass-effect border-b border-white/10">
      <div className="container mx-auto px-4">
        <div className="flex items-center justify-between h-16">
          {/* Logo */}
          <Link href="/" className="flex items-center gap-2 text-white font-bold text-lg hover:opacity-80 transition-opacity">
            <img src="/snipss-logo-new.png" alt="Snipss Detailing" className="h-10" />
          </Link>

          {/* Desktop Menu */}
          <div className="hidden md:flex items-center gap-8">
            {navItems.map((item) => (
              <Link key={item.href} href={item.href} className="text-gray-300 hover:text-white transition-colors relative group">
                {item.label}
                <span className="absolute bottom-0 left-0 w-0 h-0.5 bg-gradient-to-r from-[#0A0EEF] to-[#3D3FFF] group-hover:w-full transition-all duration-300"></span>
              </Link>
            ))}
            <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer">
              <Button className="gradient-blue glow-blue">Book Now</Button>
            </a>
          </div>

          {/* Mobile Menu Button */}
          <button
            className="md:hidden text-white"
            onClick={() => setIsOpen(!isOpen)}
          >
            {isOpen ? <X size={24} /> : <Menu size={24} />}
          </button>
        </div>

        {/* Mobile Menu */}
        {isOpen && (
          <div className="md:hidden pb-4 space-y-2">
            {navItems.map((item) => (
              <Link
                key={item.href}
                href={item.href}
                className="block px-4 py-2 text-gray-300 hover:text-white hover:bg-white/5 rounded transition-colors"
                onClick={() => setIsOpen(false)}
              >
                {item.label}
              </Link>
            ))}
            <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer">
              <Button className="w-full gradient-blue glow-blue mt-2">Book Now</Button>
            </a>
          </div>
        )}
      </div>
    </nav>
  );
}
```

### 3. Home.tsx - Home Page with Sparkles Animation
```typescript
import { Button } from '@/components/ui/button';
import { Card } from '@/components/ui/card';
import { ShaderAnimation } from '@/components/ui/shader-animation';
import { SparklesCore } from '@/components/ui/sparkles';
import Navigation from '@/components/Navigation';
import Footer from '@/components/Footer';
import { Link } from 'wouter';
import { CheckCircle2, Zap, MapPin, Award } from 'lucide-react';

export default function Home() {
  const services = [
    {
      title: 'Basic Clean',
      price: '£80',
      description: 'Interior & exterior wash, vacuum, fresh scent',
    },
    {
      title: 'Deluxe Clean',
      price: '£145',
      description: 'Deep interior & exterior with multi-stage polish',
      featured: true,
    },
    {
      title: 'Interior Focus',
      price: '£80',
      description: 'Deep interior clean with odor elimination',
    },
  ];

  const features = [
    {
      icon: Award,
      title: 'Five-Star Quality',
      description: 'Premium products and meticulous attention to detail',
    },
    {
      icon: MapPin,
      title: 'Mobile Service',
      description: 'We come to your doorstep - no need to leave home',
    },
    {
      icon: Zap,
      title: 'Young Entrepreneurs',
      description: 'Two motivated 15-year-olds passionate about cars',
    },
    {
      icon: CheckCircle2,
      title: 'Honest & Reliable',
      description: 'Fair pricing and commitment to excellence',
    },
  ];

  return (
    <div className="min-h-screen bg-black">
      <Navigation />

      {/* Shader Animation Hero */}
      <section className="relative h-screen overflow-visible">
        <ShaderAnimation />
        <div className="absolute inset-0 flex flex-col items-center justify-center z-10">
          <div className="text-center space-y-6 px-4">
            <h1 className="text-5xl md:text-7xl font-bold text-white leading-tight">
              Precision <span className="text-[#0A0EEF]">&</span> Care
            </h1>
            
            <p className="text-xl md:text-2xl text-gray-300 max-w-2xl mx-auto">
              Professional mobile detailing restoring beauty and protecting value
            </p>
            
            <p className="text-lg text-gray-400">
              Mobile service by two motivated young entrepreneurs passionate about cars
            </p>

            <div className="flex flex-col sm:flex-row gap-4 justify-center pt-8 pb-12">
              <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer" className="inline-block">
                <Button size="lg" className="gradient-blue glow-blue-lg">
                  Book Now
                </Button>
              </a>
              <Link href="/services" className="inline-block">
                <Button size="lg" variant="outline" className="border-white/20 hover:bg-white/10">
                  Services
                </Button>
              </Link>
            </div>
          </div>
        </div>
        
        {/* Divider Line */}
        <div className="absolute bottom-0 left-0 right-0 h-px bg-white z-20" />
      </section>

      {/* Service Teaser */}
      <section className="py-20 px-4 bg-gradient-to-b from-black to-[#0A0A0A]">
        <div className="container mx-auto">
          <h2 className="text-4xl font-bold text-white mb-12 text-center">Our Services</h2>
          
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {services.map((service, idx) => (
              <Card 
                key={idx} 
                className={`p-8 border transition-all ${
                  service.featured 
                    ? 'border-[#0A0EEF] bg-[#0A0EEF]/10 glow-blue' 
                    : 'border-white/10 bg-white/5 hover:bg-white/10 hover:border-[#0A0EEF]'
                }`}
              >
                <h3 className="text-2xl font-bold text-white mb-2">{service.title}</h3>
                <p className="text-[#0A0EEF] font-semibold text-lg mb-3">{service.price}</p>
                <p className="text-gray-400">{service.description}</p>
              </Card>
            ))}
          </div>

          <div className="text-center mt-12">
            <Link href="/services" className="inline-block">
              <Button size="lg" className="gradient-blue glow-blue-lg">
                See All Services
              </Button>
            </Link>
          </div>
        </div>
      </section>

      {/* Why Choose Us - WITH SPARKLES ANIMATION */}
      <section className="py-20 px-4 bg-gradient-to-b from-[#0A0A0A] to-black relative">
        <div className="absolute inset-0 h-96">
          <SparklesCore
            background="transparent"
            minSize={0.4}
            maxSize={2}
            particleDensity={100}
            className="w-full h-full"
            particleColor="#0A0EEF"
            speed={3}
          />
        </div>
        <div className="container mx-auto relative z-10">
          <h2 className="text-4xl font-bold text-white mb-12 text-center">Why Choose Snipss Detailing?</h2>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            {features.map((feature, idx) => {
              const Icon = feature.icon;
              return (
                <Card key={idx} className="p-6 border-white/10 bg-white/5 hover:bg-white/10 transition-all hover:border-[#0A0EEF]">
                  <Icon className="w-8 h-8 text-[#0A0EEF] mb-4 glow-blue" />
                  <h3 className="text-lg font-semibold text-white mb-2">{feature.title}</h3>
                  <p className="text-gray-400 text-sm">{feature.description}</p>
                </Card>
              );
            })}
          </div>
        </div>
      </section>

      {/* CTA Section */}
      <section className="py-20 px-4 bg-black">
        <div className="container mx-auto">
          <Card className="p-12 border-[#0A0EEF]/30 bg-gradient-to-r from-[#0A0EEF]/10 to-transparent glow-blue text-center">
            <h2 className="text-3xl md:text-4xl font-bold text-white mb-4">Ready to Transform Your Car?</h2>
            <p className="text-gray-300 mb-8 max-w-2xl mx-auto">
              Book your detailing appointment today and experience the Snipss Detailing difference
            </p>
            <div className="flex flex-col sm:flex-row gap-4 justify-center">
              <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer" className="inline-block">
                <Button size="lg" className="gradient-blue glow-blue-lg">
                  Book on Calendly
                </Button>
              </a>
            </div>
          </Card>
        </div>
      </section>

      <Footer />
    </div>
  );
}
```


### 4. About.tsx - Border Only Around Interactive Robot UI
```typescript
import { Card } from '@/components/ui/card';
import { SplineScene } from '@/components/ui/spline-scene';

// ...inside About page header section
<div className="flex h-full">
  {/* Left content (no blue border) */}
  <div className="flex-1 p-8 relative z-10 flex flex-col justify-center">
    {/* heading + copy */}
  </div>

  {/* Right content - 3D Robot (border wraps only robot UI area) */}
  <div className="flex-1 p-4">
    <Card className="w-full h-full bg-black/[0.96] border-2 border-[#0A0EEF] glow-blue overflow-hidden">
      <SplineScene
        scene="https://prod.spline.design/kZDDjO5HuC9GJUM2/scene.splinecode"
        className="w-full h-full"
      />
    </Card>
  </div>
</div>
```

### 4. Sparkles Component (NEW UI)
```typescript
"use client";
import React, { useId, useMemo } from "react";
import { useEffect, useState } from "react";
import { cn } from "@/lib/utils";
import { motion, useAnimation } from "framer-motion";

type ParticlesProps = {
  id?: string;
  className?: string;
  background?: string;
  particleSize?: number;
  minSize?: number;
  maxSize?: number;
  speed?: number;
  particleColor?: string;
  particleDensity?: number;
};

export const SparklesCore = (props: ParticlesProps) => {
  const {
    id,
    className,
    background,
    minSize,
    maxSize,
    speed,
    particleColor,
    particleDensity,
  } = props;

  const [init, setInit] = useState(false);
  const controls = useAnimation();
  const generatedId = useId();

  useEffect(() => {
    setInit(true);
    controls.start({
      opacity: 1,
      transition: {
        duration: 1,
      },
    });
  }, [controls]);

  return (
    <motion.div animate={controls} className={cn("opacity-0", className)}>
      {init && (
        <svg
          className="w-full h-full"
          viewBox="0 0 400 400"
          xmlns="http://www.w3.org/2000/svg"
        >
          <defs>
            <style>
              {`
                @keyframes sparkle {
                  0%, 100% { opacity: 0.3; }
                  50% { opacity: 1; }
                }
                .sparkle-particle {
                  animation: sparkle ${speed || 3}s infinite;
                }
              `}
            </style>
          </defs>
          {Array.from({ length: particleDensity || 50 }).map((_, i) => (
            <circle
              key={i}
              cx={Math.random() * 400}
              cy={Math.random() * 400}
              r={Math.random() * ((maxSize || 3) - (minSize || 1)) + (minSize || 1)}
              fill={particleColor || "#ffffff"}
              className="sparkle-particle"
              style={{
                animationDelay: `${Math.random() * (speed || 3)}s`,
              }}
            />
          ))}
        </svg>
      )}
    </motion.div>
  );
};
```

### 5. Footer.tsx
```typescript
import { Link } from 'wouter';

export default function Footer() {
  return (
    <footer className="gradient-dark border-t border-white/10 mt-20">
      <div className="container mx-auto px-4 py-12">
        <div className="grid grid-cols-1 md:grid-cols-5 gap-8 mb-8">
          {/* Brand */}
          <div>
            <div className="flex items-center gap-2 mb-4">
              <img src="/snipss-logo-new.png" alt="Snipss Detailing" className="h-8" />
            </div>
            <p className="text-gray-400 text-sm">Professional mobile car detailing in Frome, UK</p>
          </div>

          {/* Quick Links */}
          <div>
            <h4 className="text-white font-semibold mb-4">Quick Links</h4>
            <ul className="space-y-2">
              <li><Link href="/"><a className="text-gray-400 hover:text-white transition-colors">Home</a></Link></li>
              <li><Link href="/services"><a className="text-gray-400 hover:text-white transition-colors">Services</a></Link></li>
              <li><Link href="/about"><a className="text-gray-400 hover:text-white transition-colors">About Us</a></Link></li>
              <li><Link href="/contact"><a className="text-gray-400 hover:text-white transition-colors">Contact</a></Link></li>
            </ul>
          </div>

          {/* Contact Info */}
          <div>
            <h4 className="text-white font-semibold mb-4">Contact Info</h4>
            <ul className="space-y-2 text-gray-400 text-sm">
              <li><a href="tel:07955142634" className="hover:text-white transition-colors">07955 142634</a></li>
              <li><a href="mailto:snipss2011@gmail.com" className="hover:text-white transition-colors">snipss2011@gmail.com</a></li>
              <li>Frome, Somerset, UK</li>
            </ul>
          </div>

          {/* Hours */}
          <div>
            <h4 className="text-white font-semibold mb-4">Hours</h4>
            <ul className="space-y-2 text-gray-400 text-sm">
              <li><strong>Mon-Fri:</strong> 4:00 PM - 9:00 PM</li>
              <li><strong>Sat-Sun:</strong> 8:00 AM - 9:00 PM</li>
              <li><strong>Holidays:</strong> 9:00 AM - 9:00 PM</li>
            </ul>
          </div>

          {/* Social */}
          <div>
            <h4 className="text-white font-semibold mb-4">Follow Us</h4>
            <div className="flex gap-3">
              <a href="#" className="w-10 h-10 rounded-full bg-white/10 hover:bg-[#0A0EEF] flex items-center justify-center transition-colors glow-blue">
                <span className="text-white text-sm">f</span>
              </a>
              <a href="#" className="w-10 h-10 rounded-full bg-white/10 hover:bg-[#0A0EEF] flex items-center justify-center transition-colors glow-blue">
                <span className="text-white text-sm">i</span>
              </a>
              <a href="#" className="w-10 h-10 rounded-full bg-white/10 hover:bg-[#0A0EEF] flex items-center justify-center transition-colors glow-blue">
                <span className="text-white text-sm">t</span>
              </a>
            </div>
          </div>
        </div>

        <div className="border-t border-white/10 pt-8 text-center text-gray-400 text-sm">
          <p>&copy; 2026 Snipss Detailing. All rights reserved.</p>
        </div>
      </div>
    </footer>
  );
}
```

### 6. index.css - Global Styling
```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
}

:root {
  --primary: #0A0EEF;
  --primary-foreground: #FFFFFF;
  --sidebar-primary: #0A0EEF;
  --sidebar-primary-foreground: #FFFFFF;
  --chart-1: #0A0EEF;
  --chart-2: #3D3FFF;
  --chart-3: #0A0EEF;
  --chart-4: #3D3FFF;
  --chart-5: #0A0EEF;
  --radius: 0.65rem;
  --background: #000000;
  --foreground: #D0D0D0;
  --card: #0A0A0A;
  --card-foreground: #D0D0D0;
  --popover: #0A0A0A;
  --popover-foreground: #FFFFFF;
  --secondary: #111111;
  --secondary-foreground: #D0D0D0;
  --muted: #1a1a1a;
  --muted-foreground: #888888;
  --accent: #0A0EEF;
  --accent-foreground: #FFFFFF;
  --destructive: #EF4444;
  --destructive-foreground: #FFFFFF;
  --border: rgba(208, 208, 208, 0.1);
  --input: rgba(208, 208, 208, 0.05);
  --ring: #0A0EEF;
  --sidebar: #0A0A0A;
  --sidebar-foreground: #D0D0D0;
  --sidebar-accent: #0A0EEF;
  --sidebar-accent-foreground: #FFFFFF;
  --sidebar-border: rgba(208, 208, 208, 0.1);
  --sidebar-ring: #0A0EEF;
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground font-sans;
    font-family: 'Montserrat', 'Poppins', sans-serif;
  }
  h1, h2, h3, h4, h5, h6 {
    font-family: 'Poppins', sans-serif;
    font-weight: 700;
  }
  button:not(:disabled),
  [role="button"]:not([aria-disabled="true"]),
  [type="button"]:not(:disabled),
  [type="submit"]:not(:disabled),
  [type="reset"]:not(:disabled),
  a[href],
  select:not(:disabled),
  input[type="checkbox"]:not(:disabled),
  input[type="radio"]:not(:disabled) {
    @apply cursor-pointer;
  }
}

@layer components {
  .container {
    width: 100%;
    margin-left: auto;
    margin-right: auto;
    padding-left: 1rem;
    padding-right: 1rem;
  }

  .flex {
    min-height: 0;
    min-width: 0;
  }

  /* Premium dark theme utilities */
  .glass-effect {
    @apply bg-black/40 backdrop-blur-md border border-white/10;
  }

  .glow-blue {
    @apply shadow-[0_0_20px_rgba(10,14,239,0.3)];
  }

  .glow-blue-lg {
    @apply shadow-[0_0_40px_rgba(10,14,239,0.4)];
  }

  .gradient-blue {
    @apply bg-gradient-to-r from-[#0A0EEF] to-[#3D3FFF];
  }

  .gradient-dark {
    @apply bg-gradient-to-br from-black via-[#0A0A0A] to-[#111111];
  }

  @media (min-width: 640px) {
    .container {
      padding-left: 1.5rem;
      padding-right: 1.5rem;
    }
  }

  @media (min-width: 1024px) {
    .container {
      padding-left: 2rem;
      padding-right: 2rem;
      max-width: 1280px;
    }
  }
}
```

---

## Color Scheme
- **Primary Black**: #000000
- **Dark Background**: #0A0A0A, #111111
- **Electric Blue**: #0A0EEF, #3D3FFF
- **Silver/White**: #D0D0D0, #FFFFFF
- **Accent**: Glow effects with blue

---

## Features
✅ Responsive design (mobile, tablet, desktop)
✅ Dark premium theme with electric blue accents
✅ Smooth shader animations on hero
✅ Sparkles particle animation in "Why Choose Us" section
✅ Sticky navigation with mobile menu
✅ Service cards with pricing
✅ Contact form
✅ Booking integration (Calendly only)
✅ Professional footer with contact info
✅ SEO optimized
✅ Fast loading with optimized assets

---

## Installation & Setup

### Prerequisites
- Node.js 18+
- pnpm (or npm/yarn)

### Steps
1. Clone the repository
2. Install dependencies: `pnpm install`
3. Start dev server: `pnpm dev`
4. Build for production: `pnpm build`

---

## Contact Information
- **Phone**: 07955 142634
- **Email**: snipss2011@gmail.com
- **Location**: Frome, Somerset, UK
- **Hours**: 
  - Mon-Fri: 4:00 PM - 9:00 PM
  - Sat-Sun: 8:00 AM - 9:00 PM
  - Holidays: 9:00 AM - 9:00 PM

---

## Booking Link
- Calendly: https://calendly.com/snipss2011

---

## Notes
- Replace `/snipss-logo-new.png` with your actual logo file in the `public` folder
- All pages are fully responsive and mobile-optimized
- The Sparkles component provides animated particle effects for visual enhancement
- Custom CSS utilities provide premium dark theme styling
