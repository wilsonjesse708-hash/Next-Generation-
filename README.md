# NXGN Fashion Website

Modern fashion and entertainment website for Sierra Leone youth with social media integration.

## Features
- Social media integration (Instagram, Twitter, TikTok)
- Sierra Leone Leones pricing
- Admin gallery management
- Interactive features (likes, shares, RSVP)
- Newsletter signup

## Tech Stack
- React + TypeScript
- Express.js backend
- Tailwind CSS
- Radix UI components


import { Switch, Route } from "wouter";
import { queryClient } from "./lib/queryClient";
import { QueryClientProvider } from "@tanstack/react-query";
import { Toaster } from "@/components/ui/toaster";
import { TooltipProvider } from "@/components/ui/tooltip";
import Home from "@/pages/home";
import NotFound from "@/pages/not-found";

function Router() {
  return (
    <Switch>
      <Route path="/" component={Home} />
      <Route component={NotFound} />
    </Switch>
  );
}

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <TooltipProvider>
        <Toaster />
        <Router />
      </TooltipProvider>
    </QueryClientProvider>
  );
}

export default App;

import express, { type Request, Response, NextFunction } from "express";
import { registerRoutes } from "./routes";
import { setupVite, serveStatic, log } from "./vite";

const app = express();
app.use(express.json());
app.use(express.urlencoded({ extended: false }));

app.use((req, res, next) => {
  const start = Date.now();
  const path = req.path;
  let capturedJsonResponse: Record<string, any> | undefined = undefined;

  const originalResJson = res.json;
  res.json = function (bodyJson, ...args) {
    capturedJsonResponse = bodyJson;
    return originalResJson.apply(res, [bodyJson, ...args]);
  };

  res.on("finish", () => {
    const duration = Date.now() - start;
    if (path.startsWith("/api")) {
      let logLine = `${req.method} ${path} ${res.statusCode} in ${duration}ms`;
      if (capturedJsonResponse) {
        logLine += ` :: ${JSON.stringify(capturedJsonResponse)}`;
      }

      if (logLine.length > 80) {
        logLine = logLine.slice(0, 79) + "…";
      }

      log(logLine);
    }
  });

  next();
});

(async () => {
  const server = await registerRoutes(app);

  app.use((err: any, _req: Request, res: Response, _next: NextFunction) => {
    const status = err.status || err.statusCode || 500;
    const message = err.message || "Internal Server Error";

    res.status(status).json({ message });
    throw err;
  });

  // importantly only setup vite in development and after
  // setting up all the other routes so the catch-all route
  // doesn't interfere with the other routes
  if (app.get("env") === "development") {
    await setupVite(app, server);
  } else {
    serveStatic(app);
  }

  // ALWAYS serve the app on the port specified in the environment variable PORT
  // Other ports are firewalled. Default to 5000 if not specified.
  // this serves both the API and the client.
  // It is the only port that is not firewalled.
  const port = parseInt(process.env.PORT || '5000', 10);
  server.listen({
    port,
    host: "0.0.0.0",
    reusePort: true,
  }, () => {
    log(`serving on port ${port}`);
  });
})();


import { sql } from "drizzle-orm";
import { pgTable, text, varchar, timestamp, integer, jsonb } from "drizzle-orm/pg-core";
import { createInsertSchema } from "drizzle-zod";
import { z } from "zod";

export const users = pgTable("users", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  username: text("username").notNull().unique(),
  email: text("email").notNull().unique(),
  password: text("password").notNull(),
  socialAccounts: jsonb("social_accounts").$type<{
    instagram?: string;
    twitter?: string;
    tiktok?: string;
    facebook?: string;
  }>(),
  createdAt: timestamp("created_at").defaultNow(),
});

export const products = pgTable("products", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  name: text("name").notNull(),
  description: text("description").notNull(),
  price: integer("price").notNull(), // in cents
  imageUrl: text("image_url").notNull(),
  category: text("category").notNull(),
  inStock: integer("in_stock").notNull().default(0),
  createdAt: timestamp("created_at").defaultNow(),
});

export const events = pgTable("events", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  title: text("title").notNull(),
  description: text("description").notNull(),
  date: timestamp("date").notNull(),
  imageUrl: text("image_url").notNull(),
  location: text("location"),
  attendeeCount: integer("attendee_count").notNull().default(0),
  createdAt: timestamp("created_at").defaultNow(),
});

export const galleryImages = pgTable("gallery_images", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  imageUrl: text("image_url").notNull(),
  caption: text("caption"),
  likes: integer("likes").notNull().default(0),
  createdAt: timestamp("created_at").defaultNow(),
});

export const contactSubmissions = pgTable("contact_submissions", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  name: text("name").notNull(),
  email: text("email").notNull(),
  subject: text("subject"),
  message: text("message").notNull(),
  createdAt: timestamp("created_at").defaultNow(),
});

export const newsletterSubscriptions = pgTable("newsletter_subscriptions", {
  id: varchar("id").primaryKey().default(sql`gen_random_uuid()`),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow(),
});

// Insert schemas
export const insertUserSchema = createInsertSchema(users).omit({
  id: true,
  createdAt: true,
});

export const insertProductSchema = createInsertSchema(products).omit({
  id: true,
  createdAt: true,
});

export const insertEventSchema = createInsertSchema(events).omit({
  id: true,
  createdAt: true,
});

export const insertGalleryImageSchema = createInsertSchema(galleryImages).omit({
  id: true,
  createdAt: true,
});

export const insertContactSubmissionSchema = createInsertSchema(contactSubmissions).omit({
  id: true,
  createdAt: true,
});

export const insertNewsletterSubscriptionSchema = createInsertSchema(newsletterSubscriptions).omit({
  id: true,
  createdAt: true,
});

// Types
export type InsertUser = z.infer<typeof insertUserSchema>;
export type User = typeof users.$inferSelect;

export type InsertProduct = z.infer<typeof insertProductSchema>;
export type Product = typeof products.$inferSelect;

export type InsertEvent = z.infer<typeof insertEventSchema>;
export type Event = typeof events.$inferSelect;

export type InsertGalleryImage = z.infer<typeof insertGalleryImageSchema>;
export type GalleryImage = typeof galleryImages.$inferSelect;

export type InsertContactSubmission = z.infer<typeof insertContactSubmissionSchema>;
export type ContactSubmission = typeof contactSubmissions.$inferSelect;

export type InsertNewsletterSubscription = z.infer<typeof insertNewsletterSubscriptionSchema>;
export type NewsletterSubscription = typeof newsletterSubscriptions.$inferSelect;


import Header from "@/components/header";
import Navigation from "@/components/navigation";
import Hero from "@/components/hero";
import About from "@/components/about";
import Shop from "@/components/shop";
import Gallery from "@/components/gallery";
import Social from "@/components/social";
import Events from "@/components/events";
import Contact from "@/components/contact";
import Footer from "@/components/footer";

export default function Home() {
  return (
    <div className="bg-black text-white font-sans">
      <Header />
      <Navigation />
      <Hero />
      <About />
      <Shop />
      <Gallery />
      <Social />
      <Events />
      <Contact />
      <Footer />
    </div>
  );
}


import type { Express } from "express";
import { createServer, type Server } from "http";
import { storage } from "./storage";
import { 
  insertContactSubmissionSchema,
  insertNewsletterSubscriptionSchema
} from "@shared/schema";

export async function registerRoutes(app: Express): Promise<Server> {
  // Get all products
  app.get("/api/products", async (req, res) => {
    try {
      const products = await storage.getProducts();
      res.json(products);
    } catch (error) {
      res.status(500).json({ message: "Failed to fetch products" });
    }
  });

  // Get all events
  app.get("/api/events", async (req, res) => {
    try {
      const events = await storage.getEvents();
      res.json(events);
    } catch (error) {
      res.status(500).json({ message: "Failed to fetch events" });
    }
  });

  // Get gallery images
  app.get("/api/gallery", async (req, res) => {
    try {
      const images = await storage.getGalleryImages();
      res.json(images);
    } catch (error) {
      res.status(500).json({ message: "Failed to fetch gallery images" });
    }
  });

  // Like a gallery image
  app.post("/api/gallery/:id/like", async (req, res) => {
    try {
      const { id } = req.params;
      const image = await storage.getGalleryImages();
      const currentImage = image.find(img => img.id === id);
      
      if (!currentImage) {
        return res.status(404).json({ message: "Image not found" });
      }

      const updatedImage = await storage.updateImageLikes(id, currentImage.likes + 1);
      res.json(updatedImage);
    } catch (error) {
      res.status(500).json({ message: "Failed to like image" });
    }
  });

  // RSVP to event
  app.post("/api/events/:id/rsvp", async (req, res) => {
    try {
      const { id } = req.params;
      const events = await storage.getEvents();
      const currentEvent = events.find(event => event.id === id);
      
      if (!currentEvent) {
        return res.status(404).json({ message: "Event not found" });
      }

      const updatedEvent = await storage.updateEventAttendeeCount(id, currentEvent.attendeeCount + 1);
      res.json(updatedEvent);
    } catch (error) {
      res.status(500).json({ message: "Failed to RSVP to event" });
    }
  });

  // Submit contact form
  app.post("/api/contact", async (req, res) => {
    try {
      const validatedData = insertContactSubmissionSchema.parse(req.body);
      const submission = await storage.createContactSubmission(validatedData);
      res.json({ message: "Message sent successfully", submission });
    } catch (error) {
      res.status(400).json({ message: "Invalid contact form data" });
    }
  });

  // Subscribe to newsletter
  app.post("/api/newsletter", async (req, res) => {
    try {
      const validatedData = insertNewsletterSubscriptionSchema.parse(req.body);
      
      // Check if email already exists
      const existing = await storage.getNewsletterSubscription(validatedData.email);
      if (existing) {
        return res.status(400).json({ message: "Email already subscribed" });
      }

      const subscription = await storage.createNewsletterSubscription(validatedData);
      res.json({ message: "Successfully subscribed to newsletter", subscription });
    } catch (error) {
      res.status(400).json({ message: "Invalid email address" });
    }
  });

  // Delete gallery image (admin only)
  app.delete("/api/gallery/:id", async (req, res) => {
    try {
      const { id } = req.params;
      const deleted = await storage.deleteGalleryImage(id);
      
      if (!deleted) {
        return res.status(404).json({ message: "Image not found" });
      }

      res.json({ message: "Image deleted successfully" });
    } catch (error) {
      res.status(500).json({ message: "Failed to delete image" });
    }
  });

  // Social sharing endpoint (for tracking purposes)
  app.post("/api/share", async (req, res) => {
    try {
      const { platform, contentType, contentId } = req.body;
      // In a real implementation, this would track social shares
      console.log(`Shared ${contentType} ${contentId} to ${platform}`);
      res.json({ message: "Share tracked successfully" });
    } catch (error) {
      res.status(500).json({ message: "Failed to track share" });
    }
  });

  const httpServer = createServer(app);
  return httpServer;
}


import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";
import runtimeErrorOverlay from "@replit/vite-plugin-runtime-error-modal";

export default defineConfig({
  plugins: [
    react(),
    runtimeErrorOverlay(),
    ...(process.env.NODE_ENV !== "production" &&
    process.env.REPL_ID !== undefined
      ? [
          await import("@replit/vite-plugin-cartographer").then((m) =>
            m.cartographer(),
          ),
        ]
      : []),
  ],
  resolve: {
    alias: {
      "@": path.resolve(import.meta.dirname, "client", "src"),
      "@shared": path.resolve(import.meta.dirname, "shared"),
      "@assets": path.resolve(import.meta.dirname, "attached_assets"),
    },
  },
  root: path.resolve(import.meta.dirname, "client"),
  build: {
    outDir: path.resolve(import.meta.dirname, "dist/public"),
    emptyOutDir: true,
  },
  server: {
    fs: {
      strict: true,
      deny: ["**/.*"],
    },
  },
});

import type { Config } from "tailwindcss";

export default {
  darkMode: ["class"],
  content: ["./client/index.html", "./client/src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      colors: {
        background: "var(--background)",
        foreground: "var(--foreground)",
        card: {
          DEFAULT: "var(--card)",
          foreground: "var(--card-foreground)",
        },
        popover: {
          DEFAULT: "var(--popover)",
          foreground: "var(--popover-foreground)",
        },
        primary: {
          DEFAULT: "var(--primary)",
          foreground: "var(--primary-foreground)",
        },
        secondary: {
          DEFAULT: "var(--secondary)",
          foreground: "var(--secondary-foreground)",
        },
        muted: {
          DEFAULT: "var(--muted)",
          foreground: "var(--muted-foreground)",
        },
        accent: {
          DEFAULT: "var(--accent)",
          foreground: "var(--accent-foreground)",
        },
        destructive: {
          DEFAULT: "var(--destructive)",
          foreground: "var(--destructive-foreground)",
        },
        border: "var(--border)",
        input: "var(--input)",
        ring: "var(--ring)",
        chart: {
          "1": "var(--chart-1)",
          "2": "var(--chart-2)",
          "3": "var(--chart-3)",
          "4": "var(--chart-4)",
          "5": "var(--chart-5)",
        },
        sidebar: {
          DEFAULT: "var(--sidebar-background)",
          foreground: "var(--sidebar-foreground)",
          primary: "var(--sidebar-primary)",
          "primary-foreground": "var(--sidebar-primary-foreground)",
          accent: "var(--sidebar-accent)",
          "accent-foreground": "var(--sidebar-accent-foreground)",
          border: "var(--sidebar-border)",
          ring: "var(--sidebar-ring)",
        },
      },
      keyframes: {
        "accordion-down": {
          from: {
            height: "0",
          },
          to: {
            height: "var(--radix-accordion-content-height)",
          },
        },
        "accordion-up": {
          from: {
            height: "var(--radix-accordion-content-height)",
          },
          to: {
            height: "0",
          },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate"), require("@tailwindcss/typography")],
} satisfies Config;

{
  "include": ["client/src/**/*", "shared/**/*", "server/**/*"],
  "exclude": ["node_modules", "build", "dist", "**/*.test.ts"],
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/typescript/tsbuildinfo",
    "noEmit": true,
    "module": "ESNext",
    "strict": true,
    "lib": ["esnext", "dom", "dom.iterable"],
    "jsx": "preserve",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "allowImportingTsExtensions": true,
    "moduleResolution": "bundler",
    "baseUrl": ".",
    "types": ["node", "vite/client"],
    "paths": {
      "@/*": ["./client/src/*"],
      "@shared/*": ["./shared/*"]
    }
  }
}

import { useQuery } from "@tanstack/react-query";
import { FaInstagram, FaTwitter } from "react-icons/fa";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { useToast } from "@/hooks/use-toast";
import type { Product } from "@shared/schema";

export default function Shop() {
  const { toast } = useToast();
  
  const { data: products, isLoading } = useQuery<Product[]>({
    queryKey: ["/api/products"],
  });

  const handleShare = async (platform: string, productId: string, productName: string) => {
    try {
      await fetch("/api/share", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ 
          platform, 
          contentType: "product", 
          contentId: productId 
        })
      });
      
      toast({
        title: "Shared!",
        description: `${productName} shared to ${platform}`,
      });
    } catch (error) {
      toast({
        title: "Error",
        description: "Failed to share product",
        variant: "destructive",
      });
    }
  };

  const handleAddToCart = (productName: string) => {
    toast({
      title: "Added to Cart!",
      description: `${productName} has been added to your cart`,
    });
  };

  if (isLoading) {
    return (
      <section id="shop" className="py-20 px-4 bg-gray-900">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text">Shop NXGN</h2>
            <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          </div>
          <div className="grid md:grid-cols-3 gap-8">
            {[1, 2, 3].map((i) => (
              <div key={i} className="bg-gray-800 rounded-2xl overflow-hidden animate-pulse">
                <div className="w-full h-48 bg-gray-700"></div>
                <div className="p-6">
                  <div className="h-6 bg-gray-700 rounded mb-2"></div>
                  <div className="h-4 bg-gray-700 rounded mb-4"></div>
                  <div className="h-8 bg-gray-700 rounded"></div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>
    );
  }

  return (
    <section id="shop" className="py-20 px-4 bg-gray-900">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text" data-testid="shop-title">
            Shop NXGN
          </h2>
          <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          <p className="text-xl text-gray-300" data-testid="shop-subtitle">
            Discover our latest drops and exclusive collections
          </p>
        </div>
        <div className="grid md:grid-cols-3 gap-8">
          {products?.map((product) => (
            <Card key={product.id} className="bg-gray-800 rounded-2xl overflow-hidden card-hover shadow-xl border-0">
              <img 
                src={product.imageUrl}
                alt={product.name}
                className="w-full h-48 object-cover"
                data-testid={`product-image-${product.id}`}
              />
              <CardContent className="p-6">
                <h3 className="text-xl font-bold mb-2" data-testid={`product-name-${product.id}`}>
                  {product.name}
                </h3>
                <p className="text-gray-400 mb-4" data-testid={`product-description-${product.id}`}>
                  {product.description}
                </p>
                <div className="flex justify-between items-center mb-4">
                  <span className="text-2xl font-bold gradient-text" data-testid={`product-price-${product.id}`}>
                    Le {product.price.toLocaleString()}
                  </span>
                  <div className="flex space-x-2">
                    <button 
                      onClick={() => handleShare("instagram", product.id, product.name)}
                      className="text-gray-400 hover:text-nxgn-pink transition-colors"
                      data-testid={`share-instagram-${product.id}`}
                    >
                      <FaInstagram />
                    </button>
                    <button 
                      onClick={() => handleShare("twitter", product.id, product.name)}
                      className="text-gray-400 hover:text-nxgn-green transition-colors"
                      data-testid={`share-twitter-${product.id}`}
                    >
                      <FaTwitter />
                    </button>
                  </div>
                </div>
                <Button 
                  onClick={() => handleAddToCart(product.name)}
                  className="w-full gradient-bg text-white py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                  data-testid={`add-to-cart-${product.id}`}
                >
                  Add to Cart
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
      </div>
    </section>
  );
}

import { useState } from "react";
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { FaHeart, FaShare, FaInstagram, FaCog } from "react-icons/fa";
import { useToast } from "@/hooks/use-toast";
import { apiRequest } from "@/lib/queryClient";
import type { GalleryImage } from "@shared/schema";
import AdminGallery from "./admin-gallery";

export default function Gallery() {
  const { toast } = useToast();
  const queryClient = useQueryClient();
  const [showAdminMode, setShowAdminMode] = useState(false);
  
  const { data: images, isLoading } = useQuery<GalleryImage[]>({
    queryKey: ["/api/gallery"],
  });

  const likeMutation = useMutation({
    mutationFn: async (imageId: string) => {
      const response = await apiRequest("POST", `/api/gallery/${imageId}/like`);
      return response.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["/api/gallery"] });
      toast({
        title: "Liked!",
        description: "Thanks for showing some love!",
      });
    },
    onError: () => {
      toast({
        title: "Error",
        description: "Failed to like image",
        variant: "destructive",
      });
    },
  });

  const handleShare = async (imageId: string) => {
    try {
      await fetch("/api/share", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ 
          platform: "general", 
          contentType: "gallery", 
          contentId: imageId 
        })
      });
      
      toast({
        title: "Shared!",
        description: "Image shared successfully!",
      });
    } catch (error) {
      toast({
        title: "Error",
        description: "Failed to share image",
        variant: "destructive",
      });
    }
  };

  if (isLoading) {
    return (
      <section id="gallery" className="py-20 px-4">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text">Gallery</h2>
            <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          </div>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-12">
            {Array.from({ length: 8 }).map((_, i) => (
              <div key={i} className="aspect-square rounded-xl bg-gray-800 animate-pulse"></div>
            ))}
          </div>
        </div>
      </section>
    );
  }

  if (showAdminMode) {
    return (
      <section id="gallery" className="py-20 px-4">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-8">
            <div className="flex justify-center items-center gap-4 mb-6">
              <h2 className="text-4xl md:text-5xl font-bold gradient-text" data-testid="gallery-title">
                Gallery Admin
              </h2>
              <button
                onClick={() => setShowAdminMode(false)}
                className="text-nxgn-orange hover:text-nxgn-red transition-colors"
                data-testid="admin-toggle"
                title="Exit Admin Mode"
              >
                <FaCog className="text-2xl" />
              </button>
            </div>
            <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
            <p className="text-xl text-gray-300">
              Manage gallery images - click the gear icon to exit admin mode
            </p>
          </div>
          <AdminGallery />
        </div>
      </section>
    );
  }

  return (
    <section id="gallery" className="py-20 px-4">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <div className="flex justify-center items-center gap-4 mb-6">
            <h2 className="text-4xl md:text-5xl font-bold gradient-text" data-testid="gallery-title">
              Gallery
            </h2>
            <button
              onClick={() => setShowAdminMode(!showAdminMode)}
              className="text-gray-400 hover:text-nxgn-orange transition-colors"
              data-testid="admin-toggle"
              title="Admin Mode"
            >
              <FaCog className="text-2xl" />
            </button>
          </div>
          <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          <p className="text-xl text-gray-300" data-testid="gallery-subtitle">
            See our latest looks and behind-the-scenes moments
          </p>
        </div>
        
        <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-12">
          {images?.map((image) => (
            <div 
              key={image.id} 
              className="aspect-square rounded-xl overflow-hidden card-hover relative group"
              data-testid={`gallery-image-${image.id}`}
            >
              <img 
                src={image.imageUrl}
                alt={image.caption || "Gallery image"}
                className="w-full h-full object-cover"
              />
              <div className="absolute inset-0 bg-black bg-opacity-0 group-hover:bg-opacity-50 transition-all duration-300 flex items-center justify-center">
                <div className="opacity-0 group-hover:opacity-100 transition-opacity flex space-x-4">
                  <button 
                    onClick={() => likeMutation.mutate(image.id)}
                    disabled={likeMutation.isPending}
                    className="text-white text-2xl hover:text-nxgn-pink transition-colors flex items-center space-x-1"
                    data-testid={`like-button-${image.id}`}
                  >
                    <FaHeart />
                    <span className="text-sm">{image.likes}</span>
                  </button>
                  <button 
                    onClick={() => handleShare(image.id)}
                    className="text-white text-2xl hover:text-nxgn-green transition-colors"
                    data-testid={`share-button-${image.id}`}
                  >
                    <FaShare />
                  </button>
                </div>
              </div>
            </div>
          ))}
        </div>

        <div className="text-center">
          <button className="gradient-bg text-white px-8 py-3 rounded-full font-bold hover:opacity-90 transition-opacity">
            <FaInstagram className="inline mr-2" />
            Follow @NXGN for More
          </button>
        </div>
      </div>
    </section>
  );export default function Hero() {
  const scrollToShop = () => {
    const element = document.getElementById("shop");
    if (element) {
      element.scrollIntoView({ behavior: "smooth", block: "start" });
    }
  };

  const scrollToSocial = () => {
    const element = document.getElementById("social");
    if (element) {
      element.scrollIntoView({ behavior: "smooth", block: "start" });
    }
  };

  return (
    <div 
      className="hero relative h-screen flex items-center justify-center text-center"
      style={{
        backgroundImage: "linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1529139574466-a303027c1d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&h=1080')",
        backgroundSize: "cover",
        backgroundPosition: "center"
      }}
    >
      <div className="z-10 max-w-4xl mx-auto px-4">
        <h2 className="text-5xl md:text-7xl font-black mb-6 gradient-text" data-testid="hero-title">
          Fresh. Bold. NXGN.
        </h2>
        <p className="text-xl md:text-2xl mb-8 text-gray-200 font-medium" data-testid="hero-subtitle">
          Where Fashion Meets the Future
        </p>
        <div className="space-x-4">
          <button 
            onClick={scrollToShop}
            className="gradient-bg text-white px-8 py-4 rounded-full font-bold text-lg hover:opacity-90 transition-opacity"
            data-testid="button-shop-now"
          >
            Shop Now
          </button>
          <button 
            onClick={scrollToSocial}
            className="border-2 border-white text-white px-8 py-4 rounded-full font-bold text-lg hover:bg-white hover:text-black transition-all"
            data-testid="button-follow-us"
          >
            Follow Us
          </button>
        </div>
      </div>
    </div>
  );
}

}

import { useEffect, useState } from "react";

export default function Navigation() {
  const [isScrolled, setIsScrolled] = useState(false);

  useEffect(() => {
    const handleScroll = () => {
      setIsScrolled(window.scrollY > 100);
    };

    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  const scrollToSection = (sectionId: string) => {
    const element = document.getElementById(sectionId);
    if (element) {
      element.scrollIntoView({ behavior: "smooth", block: "start" });
    }
  };

  return (
    <nav className={`bg-gray-900 sticky top-0 z-50 border-b border-gray-800 ${isScrolled ? 'backdrop-blur-lg' : ''}`}>
      <div className="max-w-6xl mx-auto px-4">
        <div className="flex justify-center space-x-8 py-4">
          <button 
            onClick={() => scrollToSection("about")}
            className="text-white hover:text-nxgn-orange font-semibold transition-colors"
            data-testid="nav-about"
          >
            About
          </button>
          <button 
            onClick={() => scrollToSection("shop")}
            className="text-white hover:text-nxgn-pink font-semibold transition-colors"
            data-testid="nav-shop"
          >
            Shop
          </button>
          <button 
            onClick={() => scrollToSection("gallery")}
            className="text-white hover:text-nxgn-green font-semibold transition-colors"
            data-testid="nav-gallery"
          >
            Gallery
          </button>
          <button 
            onClick={() => scrollToSection("social")}
            className="text-white hover:text-nxgn-red font-semibold transition-colors"
            data-testid="nav-social"
          >
            Social
          </button>
          <button 
            onClick={() => scrollToSection("events")}
            className="text-white hover:text-nxgn-orange font-semibold transition-colors"
            data-testid="nav-events"
          >
            Events
          </button>
          <button 
            onClick={() => scrollToSection("contact")}
            className="text-white hover:text-nxgn-pink font-semibold transition-colors"
            data-testid="nav-contact"
          >
            Contact
          </button>
        </div>
      </div>
    </nav>
  );
}

import { FaInstagram, FaTwitter, FaTiktok } from "react-icons/fa";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { useToast } from "@/hooks/use-toast";

export default function Social() {
  const { toast } = useToast();

  const handleFollow = (platform: string) => {
    toast({
      title: "Redirecting...",
      description: `Opening ${platform} page`,
    });
  };

  const handleShare = async (platform: string) => {
    try {
      await fetch("/api/share", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ 
          platform, 
          contentType: "website", 
          contentId: "homepage" 
        })
      });
      
      toast({
        title: "Shared!",
        description: `NXGN shared to ${platform}`,
      });
    } catch (error) {
      toast({
        title: "Error",
        description: "Failed to share",
        variant: "destructive",
      });
    }
  };

  return (
    <section id="social" className="py-20 px-4 bg-gray-900">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text" data-testid="social-title">
            Join the NXGN Community
          </h2>
          <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          <p className="text-xl text-gray-300" data-testid="social-subtitle">
            Connect with us across all platforms
          </p>
        </div>

        <div className="grid md:grid-cols-3 gap-8 mb-12">
          {/* Instagram Feed Widget */}
          <Card className="bg-gray-800 rounded-2xl border-0">
            <CardContent className="p-6">
              <div className="flex items-center mb-4">
                <FaInstagram className="text-nxgn-pink text-2xl mr-3" />
                <div>
                  <h3 className="font-bold" data-testid="instagram-title">Instagram</h3>
                  <p className="text-gray-400 text-sm">@nxgn_official</p>
                </div>
              </div>
              <div className="space-y-3">
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="instagram-post-1">Just dropped our latest collection! 🔥</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>2 hours ago</span>
                    <span>❤️ 1.2K</span>
                  </div>
                </div>
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="instagram-post-2">Behind the scenes of our photoshoot 📸</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>5 hours ago</span>
                    <span>❤️ 856</span>
                  </div>
                </div>
              </div>
              <Button 
                onClick={() => handleFollow("Instagram")}
                className="w-full mt-4 text-nxgn-pink border border-nxgn-pink bg-transparent hover:bg-nxgn-pink hover:text-white transition-all"
                data-testid="follow-instagram"
              >
                Follow on Instagram
              </Button>
            </CardContent>
          </Card>

          {/* Twitter Feed Widget */}
          <Card className="bg-gray-800 rounded-2xl border-0">
            <CardContent className="p-6">
              <div className="flex items-center mb-4">
                <FaTwitter className="text-nxgn-green text-2xl mr-3" />
                <div>
                  <h3 className="font-bold" data-testid="twitter-title">Twitter</h3>
                  <p className="text-gray-400 text-sm">@nxgn_brand</p>
                </div>
              </div>
              <div className="space-y-3">
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="twitter-post-1">NXGN Music Night is going to be epic! 🎵 #NXGNNight</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>1 hour ago</span>
                    <span>🔄 45 💬 12</span>
                  </div>
                </div>
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="twitter-post-2">Youth empowerment through fashion 💪 #NextGeneration</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>4 hours ago</span>
                    <span>🔄 78 💬 23</span>
                  </div>
                </div>
              </div>
              <Button 
                onClick={() => handleFollow("Twitter")}
                className="w-full mt-4 text-nxgn-green border border-nxgn-green bg-transparent hover:bg-nxgn-green hover:text-white transition-all"
                data-testid="follow-twitter"
              >
                Follow on Twitter
              </Button>
            </CardContent>
          </Card>

          {/* TikTok Feed Widget */}
          <Card className="bg-gray-800 rounded-2xl border-0">
            <CardContent className="p-6">
              <div className="flex items-center mb-4">
                <FaTiktok className="text-nxgn-orange text-2xl mr-3" />
                <div>
                  <h3 className="font-bold" data-testid="tiktok-title">TikTok</h3>
                  <p className="text-gray-400 text-sm">@nxgn.official</p>
                </div>
              </div>
              <div className="space-y-3">
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="tiktok-post-1">Style transformation challenge! 💫</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>30 min ago</span>
                    <span>❤️ 5.2K 👁️ 15K</span>
                  </div>
                </div>
                <div className="bg-gray-700 rounded-lg p-3">
                  <p className="text-sm mb-2" data-testid="tiktok-post-2">How to style NXGN hoodies 🔥</p>
                  <div className="flex justify-between text-xs text-gray-400">
                    <span>2 hours ago</span>
                    <span>❤️ 3.8K 👁️ 12K</span>
                  </div>
                </div>
              </div>
              <Button 
                onClick={() => handleFollow("TikTok")}
                className="w-full mt-4 text-nxgn-orange border border-nxgn-orange bg-transparent hover:bg-nxgn-orange hover:text-white transition-all"
                data-testid="follow-tiktok"
              >
                Follow on TikTok
              </Button>
            </CardContent>
          </Card>
        </div>

        {/* Social Sharing Tools */}
        <Card className="bg-gray-800 rounded-2xl border-0">
          <CardContent className="p-8 text-center">
            <h3 className="text-2xl font-bold mb-4" data-testid="share-section-title">Share NXGN</h3>
            <p className="text-gray-400 mb-6" data-testid="share-section-subtitle">Help us spread the NXGN movement!</p>
            <div className="flex justify-center space-x-4 flex-wrap gap-4">
              <Button 
                onClick={() => handleShare("instagram")}
                className="bg-nxgn-pink text-white px-6 py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                data-testid="share-instagram"
              >
                <FaInstagram className="mr-2" />
                Share to Instagram
              </Button>
              <Button 
                onClick={() => handleShare("twitter")}
                className="bg-nxgn-green text-white px-6 py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                data-testid="share-twitter"
              >
                <FaTwitter className="mr-2" />
                Share to Twitter
              </Button>
              <Button 
                onClick={() => handleShare("tiktok")}
                className="bg-nxgn-orange text-white px-6 py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                data-testid="share-tiktok"
              >
                <FaTiktok className="mr-2" />
                Share to TikTok
              </Button>
            </div>
          </CardContent>
        </Card>
      </div>
    </section>
  );
}

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { FaInstagram, FaTwitter, FaUsers } from "react-icons/fa";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { useToast } from "@/hooks/use-toast";
import { apiRequest } from "@/lib/queryClient";
import type { Event } from "@shared/schema";

export default function Events() {
  const { toast } = useToast();
  const queryClient = useQueryClient();
  
  const { data: events, isLoading } = useQuery<Event[]>({
    queryKey: ["/api/events"],
  });

  const rsvpMutation = useMutation({
    mutationFn: async (eventId: string) => {
      const response = await apiRequest("POST", `/api/events/${eventId}/rsvp`);
      return response.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["/api/events"] });
      toast({
        title: "RSVP Confirmed!",
        description: "We'll see you at the event!",
      });
    },
    onError: () => {
      toast({
        title: "Error",
        description: "Failed to RSVP to event",
        variant: "destructive",
      });
    },
  });

  const handleShare = async (platform: string, eventId: string, eventTitle: string) => {
    try {
      await fetch("/api/share", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ 
          platform, 
          contentType: "event", 
          contentId: eventId 
        })
      });
      
      toast({
        title: "Shared!",
        description: `${eventTitle} shared to ${platform}`,
      });
    } catch (error) {
      toast({
        title: "Error",
        description: "Failed to share event",
        variant: "destructive",
      });
    }
  };

  if (isLoading) {
    return (
      <section id="events" className="py-20 px-4">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text">Upcoming Events</h2>
            <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          </div>
          <div className="grid md:grid-cols-2 gap-8">
            {[1, 2].map((i) => (
              <div key={i} className="bg-gray-800 rounded-2xl overflow-hidden animate-pulse">
                <div className="w-full h-48 bg-gray-700"></div>
                <div className="p-6">
                  <div className="h-6 bg-gray-700 rounded mb-2"></div>
                  <div className="h-4 bg-gray-700 rounded mb-4"></div>
                  <div className="h-20 bg-gray-700 rounded mb-4"></div>
                  <div className="h-10 bg-gray-700 rounded"></div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>
    );
  }

  return (
    <section id="events" className="py-20 px-4">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text" data-testid="events-title">
            Upcoming Events
          </h2>
          <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          <p className="text-xl text-gray-300" data-testid="events-subtitle">
            Don't miss out on the hottest NXGN experiences
          </p>
        </div>

        <div className="grid md:grid-cols-2 gap-8">
          {events?.map((event) => (
            <Card key={event.id} className="bg-gray-800 rounded-2xl overflow-hidden card-hover shadow-xl border-0">
              <img 
                src={event.imageUrl}
                alt={event.title}
                className="w-full h-48 object-cover"
                data-testid={`event-image-${event.id}`}
              />
              <CardContent className="p-6">
                <div className="flex justify-between items-start mb-4">
                  <div>
                    <h3 className="text-2xl font-bold mb-2" data-testid={`event-title-${event.id}`}>
                      {event.title}
                    </h3>
                    <p className="text-nxgn-orange font-semibold" data-testid={`event-date-${event.id}`}>
                      {new Date(event.date).toLocaleDateString('en-US', {
                        year: 'numeric',
                        month: 'long',
                        day: 'numeric'
                      })}
                    </p>
                  </div>
                  <div className="flex space-x-2">
                    <button 
                      onClick={() => handleShare("instagram", event.id, event.title)}
                      className="text-gray-400 hover:text-nxgn-pink transition-colors"
                      data-testid={`share-event-instagram-${event.id}`}
                    >
                      <FaInstagram className="text-xl" />
                    </button>
                    <button 
                      onClick={() => handleShare("twitter", event.id, event.title)}
                      className="text-gray-400 hover:text-nxgn-green transition-colors"
                      data-testid={`share-event-twitter-${event.id}`}
                    >
                      <FaTwitter className="text-xl" />
                    </button>
                  </div>
                </div>
                <p className="text-gray-300 mb-6" data-testid={`event-description-${event.id}`}>
                  {event.description}
                </p>
                <div className="flex justify-between items-center">
                  <Button 
                    onClick={() => rsvpMutation.mutate(event.id)}
                    disabled={rsvpMutation.isPending}
                    className="gradient-bg text-white px-6 py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                    data-testid={`rsvp-button-${event.id}`}
                  >
                    {rsvpMutation.isPending ? "RSVPing..." : "RSVP Now"}
                  </Button>
                  <div className="text-sm text-gray-400 flex items-center" data-testid={`event-attendees-${event.id}`}>
                    <FaUsers className="mr-1" />
                    <span>{event.attendeeCount} attending</span>
                  </div>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>

        <div className="mt-12 text-center">
          <Button className="border-2 border-white text-white px-8 py-3 rounded-full font-bold hover:bg-white hover:text-black transition-all bg-transparent">
            View All Events
          </Button>
        </div>
      </div>
    </section>
  );
}


import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { FaInstagram, FaTwitter, FaUsers } from "react-icons/fa";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { useToast } from "@/hooks/use-toast";
import { apiRequest } from "@/lib/queryClient";
import type { Event } from "@shared/schema";

export default function Events() {
  const { toast } = useToast();
  const queryClient = useQueryClient();
  
  const { data: events, isLoading } = useQuery<Event[]>({
    queryKey: ["/api/events"],
  });

  const rsvpMutation = useMutation({
    mutationFn: async (eventId: string) => {
      const response = await apiRequest("POST", `/api/events/${eventId}/rsvp`);
      return response.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["/api/events"] });
      toast({
        title: "RSVP Confirmed!",
        description: "We'll see you at the event!",
      });
    },
    onError: () => {
      toast({
        title: "Error",
        description: "Failed to RSVP to event",
        variant: "destructive",
      });
    },
  });

  const handleShare = async (platform: string, eventId: string, eventTitle: string) => {
    try {
      await fetch("/api/share", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ 
          platform, 
          contentType: "event", 
          contentId: eventId 
        })
      });
      
      toast({
        title: "Shared!",
        description: `${eventTitle} shared to ${platform}`,
      });
    } catch (error) {
      toast({
        title: "Error",
        description: "Failed to share event",
        variant: "destructive",
      });
    }
  };

  if (isLoading) {
    return (
      <section id="events" className="py-20 px-4">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text">Upcoming Events</h2>
            <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          </div>
          <div className="grid md:grid-cols-2 gap-8">
            {[1, 2].map((i) => (
              <div key={i} className="bg-gray-800 rounded-2xl overflow-hidden animate-pulse">
                <div className="w-full h-48 bg-gray-700"></div>
                <div className="p-6">
                  <div className="h-6 bg-gray-700 rounded mb-2"></div>
                  <div className="h-4 bg-gray-700 rounded mb-4"></div>
                  <div className="h-20 bg-gray-700 rounded mb-4"></div>
                  <div className="h-10 bg-gray-700 rounded"></div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>
    );
  }

  return (
    <section id="events" className="py-20 px-4">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <h2 className="text-4xl md:text-5xl font-bold mb-6 gradient-text" data-testid="events-title">
            Upcoming Events
          </h2>
          <div className="w-24 h-1 gradient-bg mx-auto mb-8"></div>
          <p className="text-xl text-gray-300" data-testid="events-subtitle">
            Don't miss out on the hottest NXGN experiences
          </p>
        </div>

        <div className="grid md:grid-cols-2 gap-8">
          {events?.map((event) => (
            <Card key={event.id} className="bg-gray-800 rounded-2xl overflow-hidden card-hover shadow-xl border-0">
              <img 
                src={event.imageUrl}
                alt={event.title}
                className="w-full h-48 object-cover"
                data-testid={`event-image-${event.id}`}
              />
              <CardContent className="p-6">
                <div className="flex justify-between items-start mb-4">
                  <div>
                    <h3 className="text-2xl font-bold mb-2" data-testid={`event-title-${event.id}`}>
                      {event.title}
                    </h3>
                    <p className="text-nxgn-orange font-semibold" data-testid={`event-date-${event.id}`}>
                      {new Date(event.date).toLocaleDateString('en-US', {
                        year: 'numeric',
                        month: 'long',
                        day: 'numeric'
                      })}
                    </p>
                  </div>
                  <div className="flex space-x-2">
                    <button 
                      onClick={() => handleShare("instagram", event.id, event.title)}
                      className="text-gray-400 hover:text-nxgn-pink transition-colors"
                      data-testid={`share-event-instagram-${event.id}`}
                    >
                      <FaInstagram className="text-xl" />
                    </button>
                    <button 
                      onClick={() => handleShare("twitter", event.id, event.title)}
                      className="text-gray-400 hover:text-nxgn-green transition-colors"
                      data-testid={`share-event-twitter-${event.id}`}
                    >
                      <FaTwitter className="text-xl" />
                    </button>
                  </div>
                </div>
                <p className="text-gray-300 mb-6" data-testid={`event-description-${event.id}`}>
                  {event.description}
                </p>
                <div className="flex justify-between items-center">
                  <Button 
                    onClick={() => rsvpMutation.mutate(event.id)}
                    disabled={rsvpMutation.isPending}
                    className="gradient-bg text-white px-6 py-3 rounded-full font-bold hover:opacity-90 transition-opacity border-0"
                    data-testid={`rsvp-button-${event.id}`}
                  >
                    {rsvpMutation.isPending ? "RSVPing..." : "RSVP Now"}
                  </Button>
                  <div className="text-sm text-gray-400 flex items-center" data-testid={`event-attendees-${event.id}`}>
                    <FaUsers className="mr-1" />
                    <span>{event.attendeeCount} attending</span>
                  </div>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>

        <div className="mt-12 text-center">
          <Button className="border-2 border-white text-white px-8 py-3 rounded-full font-bold hover:bg-white hover:text-black transition-all bg-transparent">
            View All Events
          </Button>
        </div>
      </div>
    </section>
  );
}

@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --background: hsl(0, 0%, 0%);
  --foreground: hsl(0, 0%, 100%);
  --muted: hsl(240, 3.7%, 15.9%);
  --muted-foreground: hsl(240, 5%, 64.9%);
  --popover: hsl(240, 10%, 3.9%);
  --popover-foreground: hsl(0, 0%, 98%);
  --card: hsl(240, 10%, 3.9%);
  --card-foreground: hsl(0, 0%, 98%);
  --border: hsl(240, 3.7%, 15.9%);
  --input: hsl(240, 3.7%, 15.9%);
  --primary: hsl(207, 90%, 54%);
  --primary-foreground: hsl(211, 100%, 99%);
  --secondary: hsl(240, 3.7%, 15.9%);
  --secondary-foreground: hsl(0, 0%, 98%);
  --accent: hsl(240, 3.7%, 15.9%);
  --accent-foreground: hsl(0, 0%, 98%);
  --destructive: hsl(0, 62.8%, 30.6%);
  --destructive-foreground: hsl(0, 0%, 98%);
  --ring: hsl(240, 4.9%, 83.9%);
  --radius: 0.5rem;
  
  /* NXGN Brand Colors */
  --nxgn-green: hsl(142, 71%, 45%);
  --nxgn-red: hsl(0, 84%, 60%);
  --nxgn-pink: hsl(330, 81%, 60%);
  --nxgn-orange: hsl(25, 95%, 53%);
}

.dark {
  --background: hsl(0, 0%, 0%);
  --foreground: hsl(0, 0%, 100%);
  --muted: hsl(240, 3.7%, 15.9%);
  --muted-foreground: hsl(240, 5%, 64.9%);
  --popover: hsl(240, 10%, 3.9%);
  --popover-foreground: hsl(0, 0%, 98%);
  --card: hsl(240, 10%, 3.9%);
  --card-foreground: hsl(0, 0%, 98%);
  --border: hsl(240, 3.7%, 15.9%);
  --input: hsl(240, 3.7%, 15.9%);
  --primary: hsl(207, 90%, 54%);
  --primary-foreground: hsl(211, 100%, 99%);
  --secondary: hsl(240, 3.7%, 15.9%);
  --secondary-foreground: hsl(0, 0%, 98%);
  --accent: hsl(240, 3.7%, 15.9%);
  --accent-foreground: hsl(0, 0%, 98%);
  --destructive: hsl(0, 62.8%, 30.6%);
  --destructive-foreground: hsl(0, 0%, 98%);
  --ring: hsl(240, 4.9%, 83.9%);
  --radius: 0.5rem;
}

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply font-sans antialiased bg-background text-foreground;
  }
}

@layer components {
  .gradient-text {
    background: linear-gradient(45deg, var(--nxgn-green), var(--nxgn-red), var(--nxgn-pink), var(--nxgn-orange));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: gradient-shift 3s ease-in-out infinite;
    background-size: 400% 400%;
  }
  
  .gradient-bg {
    background: linear-gradient(45deg, var(--nxgn-green), var(--nxgn-red), var(--nxgn-pink), var(--nxgn-orange));
    background-size: 400% 400%;
    animation: gradient-shift 3s ease-in-out infinite;
  }
  
  .gradient-border {
    background: linear-gradient(45deg, var(--nxgn-green), var(--nxgn-red), var(--nxgn-pink), var(--nxgn-orange));
    padding: 2px;
    border-radius: 12px;
    background-size: 400% 400%;
    animation: gradient-shift 3s ease-in-out infinite;
  }
  
  @keyframes gradient-shift {
    0%, 100% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
  }
  
  .social-hover {
    @apply transition-transform duration-300 ease-in-out;
  }
  
  .social-hover:hover {
    transform: translateY(-2px);
  }
  
  .card-hover {
    @apply transition-transform duration-300 ease-in-out;
  }
  
  .card-hover:hover {
    transform: translateY(-4px);
  }

  .nxgn-green {
    color: var(--nxgn-green);
  }

  .nxgn-red {
    color: var(--nxgn-red);
  }

  .nxgn-pink {
    color: var(--nxgn-pink);
  }

  .nxgn-orange {
    color: var(--nxgn-orange);
  }

  .bg-nxgn-green {
    background-color: var(--nxgn-green);
  }

  .bg-nxgn-red {
    background-color: var(--nxgn-red);
  }

  .bg-nxgn-pink {
    background-color: var(--nxgn-pink);
  }

  .bg-nxgn-orange {
    background-color: var(--nxgn-orange);
  }

  .border-nxgn-green {
    border-color: var(--nxgn-green);
  }

  .border-nxgn-red {
    border-color: var(--nxgn-red);
  }

  .border-nxgn-pink {
    border-color: var(--nxgn-pink);
  }

  .border-nxgn-orange {
    border-color: var(--nxgn-orange);
  }

  .text-nxgn-green {
    color: var(--nxgn-green);
  }

  .text-nxgn-red {
    color: var(--nxgn-red);
  }

  .text-nxgn-pink {
    color: var(--nxgn-pink);
  }

  .text-nxgn-orange {
    color: var(--nxgn-orange);
  }

  .hover\:text-nxgn-green:hover {
    color: var(--nxgn-green);
  }

  .hover\:text-nxgn-red:hover {
    color: var(--nxgn-red);
  }

  .hover\:text-nxgn-pink:hover {
    color: var(--nxgn-pink);
  }

  .hover\:text-nxgn-orange:hover {
    color: var(--nxgn-orange);
  }

  .hover\:bg-nxgn-green:hover {
    background-color: var(--nxgn-green);
  }

  .hover\:bg-nxgn-red:hover {
    background-color: var(--nxgn-red);
  }

  .hover\:bg-nxgn-pink:hover {
    background-color: var(--nxgn-pink);
  }

  .hover\:bg-nxgn-orange:hover {
    background-color: var(--nxgn-orange);
  }
}




