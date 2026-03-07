# Snipss Detailing - Updated Complete Website Code

## Latest Updates

✅ Added electric blue border with glow effect around interactive 3D robot UI only
✅ Replaced all SimplyBook booking links with Calendly throughout website
✅ All booking buttons now point to Calendly only (`https://calendly.com/snipss2011`)

---

## Project Structure

```bash
snipss-detailing-react/
├── client/
│   ├── public/
│   │   ├── snipss-logo-new.png
│   │   ├── favicon.ico
│   │   └── robots.txt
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
│   │   │       ├── spotlight.tsx
│   │   │       ├── sparkles.tsx
│   │   │       ├── shader-animation.tsx
│   │   │       ├── spline-scene.tsx
│   │   │       ├── background-paths.tsx
│   │   │       └── [other shadcn/ui components]
│   │   ├── contexts/
│   │   │   └── ThemeContext.tsx
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   └── index.html
├── server/
│   └── index.ts
├── package.json
└── README.md
```

---

## 1) `client/src/App.tsx`

```tsx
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
      <Route path="/" component={Home} />
      <Route path="/services" component={Services} />
      <Route path="/about" component={About} />
      <Route path="/contact" component={Contact} />
      <Route path="/404" component={NotFound} />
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

## 2) `client/src/components/Navigation.tsx`

```tsx
import { useState } from "react";
import { Link } from "wouter";
import { Menu, X } from "lucide-react";
import { Button } from "@/components/ui/button";

export default function Navigation() {
  const [isOpen, setIsOpen] = useState(false);

  const navItems = [
    { label: "Home", href: "/" },
    { label: "Services", href: "/services" },
    { label: "About", href: "/about" },
    { label: "Contact", href: "/contact" },
  ];

  return (
    <nav className="sticky top-0 z-50 glass-effect border-b border-white/10">
      <div className="container mx-auto px-4">
        <div className="flex items-center justify-between h-16">
          <Link
            href="/"
            className="flex items-center gap-2 text-white font-bold text-lg hover:opacity-80 transition-opacity"
          >
            <img src="/snipss-logo-new.png" alt="Snipss Detailing" className="h-10" />
          </Link>

          <div className="hidden md:flex items-center gap-8">
            {navItems.map((item) => (
              <Link
                key={item.href}
                href={item.href}
                className="text-gray-300 hover:text-white transition-colors relative group"
              >
                {item.label}
                <span className="absolute bottom-0 left-0 w-0 h-0.5 bg-gradient-to-r from-[#0A0EEF] to-[#3D3FFF] group-hover:w-full transition-all duration-300" />
              </Link>
            ))}
            <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer">
              <Button className="gradient-blue glow-blue">Book Now</Button>
            </a>
          </div>

          <button className="md:hidden text-white" onClick={() => setIsOpen(!isOpen)}>
            {isOpen ? <X size={24} /> : <Menu size={24} />}
          </button>
        </div>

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

## 3) `client/src/pages/Home.tsx`

```tsx
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import { ShaderAnimation } from "@/components/ui/shader-animation";
import { SparklesCore } from "@/components/ui/sparkles";
import Navigation from "@/components/Navigation";
import Footer from "@/components/Footer";
import { Link } from "wouter";
import { CheckCircle2, Zap, MapPin, Award } from "lucide-react";

export default function Home() {
  const services = [
    { title: "Basic Clean", price: "£80", description: "Interior & exterior wash, vacuum, fresh scent" },
    {
      title: "Deluxe Clean",
      price: "£145",
      description: "Deep interior & exterior with multi-stage polish",
      featured: true,
    },
    { title: "Interior Focus", price: "£80", description: "Deep interior clean with odor elimination" },
  ];

  const features = [
    { icon: Award, title: "Five-Star Quality", description: "Premium products and meticulous attention to detail" },
    { icon: MapPin, title: "Mobile Service", description: "We come to your doorstep - no need to leave home" },
    { icon: Zap, title: "Young Entrepreneurs", description: "Two motivated 15-year-olds passionate about cars" },
    { icon: CheckCircle2, title: "Honest & Reliable", description: "Fair pricing and commitment to excellence" },
  ];

  return (
    <div className="min-h-screen bg-black">
      <Navigation />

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
                <Button size="lg" className="gradient-blue glow-blue-lg">Book Now</Button>
              </a>
              <Link href="/services" className="inline-block">
                <Button size="lg" variant="outline" className="border-white/20 hover:bg-white/10">Services</Button>
              </Link>
            </div>
          </div>
        </div>

        <div className="absolute bottom-0 left-0 right-0 h-px bg-white z-20" />
      </section>

      <section className="py-20 px-4 bg-gradient-to-b from-black to-[#0A0A0A]">
        <div className="container mx-auto">
          <h2 className="text-4xl font-bold text-white mb-12 text-center">Our Services</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            {services.map((service, idx) => (
              <Card
                key={idx}
                className={`p-8 border transition-all ${
                  service.featured
                    ? "border-[#0A0EEF] bg-[#0A0EEF]/10 glow-blue"
                    : "border-white/10 bg-white/5 hover:bg-white/10 hover:border-[#0A0EEF]"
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
              <Button size="lg" className="gradient-blue glow-blue-lg">See All Services</Button>
            </Link>
          </div>
        </div>
      </section>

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

      <section className="py-20 px-4 bg-black">
        <div className="container mx-auto">
          <Card className="p-12 border-[#0A0EEF]/30 bg-gradient-to-r from-[#0A0EEF]/10 to-transparent glow-blue text-center">
            <h2 className="text-3xl md:text-4xl font-bold text-white mb-4">Ready to Transform Your Car?</h2>
            <p className="text-gray-300 mb-8 max-w-2xl mx-auto">
              Book your detailing appointment today and experience the Snipss Detailing difference
            </p>
            <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer" className="inline-block">
              <Button size="lg" className="gradient-blue glow-blue-lg">Book on Calendly</Button>
            </a>
          </Card>
        </div>
      </section>

      <Footer />
    </div>
  );
}
```

## 4) `client/src/pages/About.tsx`

```tsx
import { Card } from "@/components/ui/card";
import { SplineScene } from "@/components/ui/spline-scene";
import { Spotlight } from "@/components/ui/spotlight";
import Navigation from "@/components/Navigation";
import Footer from "@/components/Footer";

export default function About() {
  return (
    <div className="min-h-screen gradient-dark">
      <Navigation />

      <section className="relative w-full bg-black/[0.96] overflow-hidden">
        <div className="w-full h-[500px] bg-black/[0.96] relative overflow-hidden">
          <Spotlight className="-top-40 left-0 md:left-60 md:-top-20" fill="white" />

          <div className="flex h-full">
            <div className="flex-1 p-8 relative z-10 flex flex-col justify-center">
              <h1 className="text-4xl md:text-5xl font-bold bg-clip-text text-transparent bg-gradient-to-b from-neutral-50 to-neutral-400">
                About Us
              </h1>
              <p className="mt-4 text-neutral-300 max-w-lg">
                Young entrepreneurs with a passion for cars and excellence. Premium mobile car detailing serving Frome with precision, care, and five-star results.
              </p>
            </div>

            {/* Border ONLY around robot UI */}
            <div className="flex-1 p-4">
              <Card className="w-full h-full bg-black/[0.96] border-2 border-[#0A0EEF] glow-blue overflow-hidden">
                <SplineScene
                  scene="https://prod.spline.design/kZDDjO5HuC9GJUM2/scene.splinecode"
                  className="w-full h-full"
                />
              </Card>
            </div>
          </div>
        </div>
      </section>

      <Footer />
    </div>
  );
}
```

## 5) `client/src/pages/Services.tsx`

```tsx
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import Navigation from "@/components/Navigation";
import Footer from "@/components/Footer";

export default function Services() {
  const services = [
    { title: "Basic Clean", price: "£80", description: "Perfect for regular maintenance." },
    { title: "Deluxe Clean", price: "£145", description: "Our most popular package.", featured: true },
    { title: "Interior Focus", price: "£80", description: "Deep interior cleaning." },
    { title: "Exterior Focus", price: "£70", description: "Professional exterior detailing." },
  ];

  return (
    <div className="min-h-screen gradient-dark">
      <Navigation />
      <section className="py-20 px-4">
        <div className="container mx-auto space-y-8">
          {services.map((service, idx) => (
            <Card key={idx} className={`p-8 ${service.featured ? "border-[#0A0EEF]" : "border-white/10"}`}>
              <h2 className="text-3xl font-bold text-white">{service.title}</h2>
              <p className="text-[#0A0EEF] font-bold">{service.price}</p>
              <p className="text-gray-300 mb-4">{service.description}</p>
              <a href="https://calendly.com/snipss2011" target="_blank" rel="noopener noreferrer">
                <Button className="gradient-blue glow-blue-lg">Book {service.title}</Button>
              </a>
            </Card>
          ))}
        </div>
      </section>
      <Footer />
    </div>
  );
}
```

## 6) `client/src/index.css`

```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

:root {
  --primary: #0A0EEF;
  --primary-foreground: #FFFFFF;
  --background: #000000;
  --foreground: #D0D0D0;
  --card: #0A0A0A;
  --card-foreground: #D0D0D0;
  --border: rgba(208, 208, 208, 0.1);
  --ring: #0A0EEF;
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }

  body {
    @apply bg-background text-foreground font-sans;
    font-family: "Montserrat", "Poppins", sans-serif;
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

  .gradient-dark {
    @apply bg-gradient-to-b from-black to-[#0A0A0A];
  }

  .gradient-blue {
    @apply bg-gradient-to-r from-[#0A0EEF] to-[#3D3FFF] text-white;
  }

  .glass-effect {
    @apply bg-black/80 backdrop-blur-md;
  }

  .glow-blue {
    @apply shadow-[0_0_20px_rgba(10,14,239,0.3)];
  }

  .glow-blue-lg {
    @apply shadow-[0_0_30px_rgba(10,14,239,0.5)];
  }
}
```

---

## Installation & Setup

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

## Booking Link

- Calendly: https://calendly.com/snipss2011
