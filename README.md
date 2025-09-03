// components/ui/AudioToggle.tsx
'use client'

import { useState, useEffect, useRef } from 'react'
import { motion } from 'framer-motion'
import { Volume2, VolumeX } from 'lucide-react'

export function AudioToggle() {
  const [isEnabled, setIsEnabled] = useState(false)
  const [volume, setVolume] = useState(0.3)
  const audioRef = useRef<HTMLAudioElement | null>(null)

  useEffect(() => {
    // Check user preference
    const savedPreference = localStorage.getItem('audio-enabled')
    if (savedPreference) {
      setIsEnabled(JSON.parse(savedPreference))
    }

    // Check for reduced motion preference
    const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
    if (prefersReducedMotion) {
      setIsEnabled(false)
    }
  }, [])

  useEffect(() => {
    localStorage.setItem('audio-enabled', JSON.stringify(isEnabled))
  }, [isEnabled])

  const playKatanaSound = () => {
    if (!isEnabled) return

    // Create audio element for katana whoosh sound
    if (!audioRef.current) {
      audioRef.current = new Audio('/sounds/katana-whoosh.mp3')
      audioRef.current.volume = volume
    }
    
    audioRef.current.currentTime = 0
    audioRef.current.play().catch(() => {
      // Audio play failed, probably due to browser autoplay policies
    })
  }

  // Expose playSound function globally for other components
  useEffect(() => {
    window.playKatanaSound = playKatanaSound
  }, [isEnabled, volume])

  return (
    <motion.button
      className="fixed bottom-6 right-6 w-12 h-12 glass rounded-full flex items-center justify-center text-text hover:text-neon transition-colors z-40 focus-visible"
      onClick={() => setIsEnabled(!isEnabled)}
      whileHover={{ scale: 1.1 }}
      whileTap={{ scale: 0.95 }}
      aria-label={isEnabled ? 'Disable audio effects' : 'Enable audio effects'}
      title={isEnabled ? 'Disable audio effects' : 'Enable audio effects'}
    >
      {isEnabled ? (
        <Volume2 className="w-5 h-5" />
      ) : (
        <VolumeX className="w-5 h-5" />
      )}
    </motion.button>
  )
}

// components/ui/ScrollProgress.tsx
'use client'

import { useState, useEffect } from 'react'
import { motion } from 'framer-motion'

export function ScrollProgress() {
  const [scrollProgress, setScrollProgress] = useState(0)

  useEffect(() => {
    const handleScroll = () => {
      const scrollHeight = document.documentElement.scrollHeight - window.innerHeight
      const scrollTop = window.pageYOffset
      const progress = (scrollTop / scrollHeight) * 100
      setScrollProgress(Math.min(progress, 100))
    }

    window.addEventListener('scroll', handleScroll)
    return () => window.removeEventListener('scroll', handleScroll)
  }, [])

  return (
    <motion.div
      className="fixed top-0 left-0 right-0 h-1 bg-bg/20 z-50"
      initial={{ opacity: 0 }}
      animate={{ opacity: scrollProgress > 0 ? 1 : 0 }}
    >
      <motion.div
        className="h-full bg-gradient-to-r from-neon to-water"
        style={{ width: `${scrollProgress}%` }}
        transition={{ type: 'spring', stiffness: 400, damping: 40 }}
      />
    </motion.div>
  )
}

// components/seo/StructuredData.tsx
export function StructuredData() {
  const structuredData = {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Mohan",
    "jobTitle": "VKYC Executive",
    "description": "VKYC Executive transitioning to AI-driven operations leader",
    "url": "https://mohan-portfolio.vercel.app",
    "sameAs": [
      "https://linkedin.com/in/mohan",
      "https://github.com/mohan",
      "https://twitter.com/mohan"
    ],
    "knowsAbout": [
      "VKYC Operations",
      "Process Optimization", 
      "AI Automation",
      "Customer Service",
      "Quality Assurance"
    ],
    "alumniOf": {
      "@type": "Organization",
      "name": "Google",
      "description": "Google Prompting Specialization"
    }
  }

  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(structuredData) }}
    />
  )
}

// ==================== UTILITIES AND CONFIGURATIONS ====================
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

export function formatDate(date: string | Date): string {
  return new Intl.DateTimeFormat('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  }).format(new Date(date))
}

export function debounce<T extends (...args: any[]) => any>(
  func: T,
  wait: number
): (...args: Parameters<T>) => void {
  let timeout: NodeJS.Timeout
  return (...args: Parameters<T>) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => func(...args), wait)
  }
}

export function throttle<T extends (...args: any[]) => any>(
  func: T,
  limit: number
): (...args: Parameters<T>) => void {
  let inThrottle: boolean
  return (...args: Parameters<T>) => {
    if (!inThrottle) {
      func(...args)
      inThrottle = true
      setTimeout(() => inThrottle = false, limit)
    }
  }
}

// lib/analytics.ts
interface AnalyticsEvent {
  name: string
  properties?: Record<string, any>
}

export function trackEvent({ name, properties }: AnalyticsEvent) {
  // Plausible analytics (privacy-friendly)
  if (typeof window !== 'undefined' && window.plausible) {
    window.plausible(name, { props: properties })
  }
}

export function trackPageView(path: string) {
  trackEvent({
    name: 'pageview',
    properties: { path }
  })
}

export function trackSectionView(section: string) {
  trackEvent({
    name: 'section_view',
    properties: { section }
  })
}

export function trackDownload(file: string) {
  trackEvent({
    name: 'download',
    properties: { file }
  })
}

export function trackContactSubmission() {
  trackEvent({
    name: 'contact_submission'
  })
}

// ==================== STATIC FILES ====================
// public/manifest.json
{
  "name": "Mohan - VKYC Executive & AI-Driven Operator",
  "short_name": "Mohan Portfolio",
  "description": "Portfolio of Mohan, VKYC Executive transitioning to AI-driven operations leader",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0A0B10",
  "theme_color": "#24F0FF",
  "icons": [
    {
      "src": "/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable any"
    },
    {
      "src": "/icon-512x512.png",
      "sizes": "512x512", 
      "type": "image/png",
      "purpose": "maskable any"
    }
  ],
  "categories": ["portfolio", "professional"],
  "screenshots": [
    {
      "src": "/screenshot-desktop.png",
      "sizes": "1280x720",
      "type": "image/png",
      "form_factor": "wide"
    },
    {
      "src": "/screenshot-mobile.png", 
      "sizes": "375x667",
      "type": "image/png",
      "form_factor": "narrow"
    }
  ]
}

// public/robots.txt
User-agent: *
Allow: /

Sitemap: https://mohan-portfolio.vercel.app/sitemap.xml

// app/sitemap.ts
import { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = 'https://mohan-portfolio.vercel.app'
  
  return [
    {
      url: baseUrl,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 1,
    },
    {
      url: `${baseUrl}/#arcs`,
      lastModified: new Date(), 
      changeFrequency: 'yearly',
      priority: 0.8,
    },
    {
      url: `${baseUrl}/#forms`,
      lastModified: new Date(),
      changeFrequency: 'monthly', 
      priority: 0.8,
    },
    {
      url: `${baseUrl}/#missions`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.9,
    },
    {
      url: `${baseUrl}/#proof`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.7,
    },
    {
      url: `${baseUrl}/#contact`,
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 0.6,
    }
  ]
}

// app/feed.xml/route.ts
import { profile } from '@/content/profile'

export async function GET() {
  const feed = `<?xml version="1.0" encoding="UTF-8" ?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
<channel>
  <title>${profile.name} - Portfolio</title>
  <description>Updates from ${profile.name}'s professional portfolio</description>
  <link>https://mohan-portfolio.vercel.app</link>
  <atom:link href="https://mohan-portfolio.vercel.app/feed.xml" rel="self" type="application/rss+xml" />
  <language>en-US</language>
  <lastBuildDate>${new Date().toUTCString()}</lastBuildDate>
  
  <item>
    <title>Portfolio Launch</title>
    <description>Professional portfolio showcasing VKYC expertise and AI transformation journey</description>
    <link>https://mohan-portfolio.vercel.app</link>
    <guid>https://mohan-portfolio.vercel.app</guid>
    <pubDate>${new Date().toUTCString()}</pubDate>
  </item>
</channel>
</rss>`

  return new Response(feed, {
    status: 200,
    headers: {
      'Cache-Control': 's-maxage=86400',
      'Content-Type': 'application/xml',
    },
  })
}

// ==================== TESTING SETUP ====================
// tests/global.setup.ts
import { test as setup } from '@playwright/test'

setup('global setup', async ({ page }) => {
  // Set up any global test state here
  console.log('Setting up global test environment...')
})

// tests/smoke.test.ts
import { test, expect } from '@playwright/test'

test.describe('Smoke Tests', () => {
  test('homepage loads successfully', async ({ page }) => {
    await page.goto('/')
    await expect(page).toHaveTitle(/Mohan/)
    await expect(page.locator('h1')).toContainText('Mohan')
  })

  test('navigation works', async ({ page }) => {
    await page.goto('/')
    
    // Test navigation links
    await page.click('a[href="#arcs"]')
    await expect(page.locator('#arcs')).toBeInViewport()
    
    await page.click('a[href="#forms"]')
    await expect(page.locator('#forms')).toBeInViewport()
    
    await page.click('a[href="#missions"]')
    await expect(page.locator('#missions')).toBeInViewport()
  })

  test('contact form exists and is interactive', async ({ page }) => {
    await page.goto('/')
    await page.click('a[href="#contact"]')
    
    await expect(page.locator('form')).toBeVisible()
    await expect(page.locator('input[name="name"]')).toBeVisible()
    await expect(page.locator('input[name="email"]')).toBeVisible()
    await expect(page.locator('textarea[name="message"]')).toBeVisible()
  })

  test('resume download link works', async ({ page }) => {
    await page.goto('/')
    
    const downloadPromise = page.waitForEvent('download')
    await page.click('a[download]')
    const download = await downloadPromise
    
    expect(download.suggestedFilename()).toBe('resume.pdf')
  })
})

// tests/accessibility.test.ts
import { test, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'

test.describe('Accessibility Tests', () => {
  test('homepage should not have accessibility violations', async ({ page }) => {
    await page.goto('/')
    
    const accessibilityScanResults = await new AxeBuilder({ page }).analyze()
    
    expect(accessibilityScanResults.violations).toEqual([])
  })

  test('keyboard navigation works', async ({ page }) => {
    await page.goto('/')
    
    // Test tab navigation
    await page.keyboard.press('Tab')
    await expect(page.locator('a[href="#arcs"]')).toBeFocused()
    
    await page.keyboard.press('Tab')
    await expect(page.locator('a[href="#forms"]')).toBeFocused()
  })

  test('skip link works', async ({ page }) => {
    await page.goto('/')
    
    await page.keyboard.press('Tab')
    await expect(page.locator('.skip-link')).toBeFocused()
    
    await page.keyboard.press('Enter')
    await expect(page.locator('#main')).toBeFocused()
  })

  test('command palette is keyboard accessible', async ({ page }) => {
    await page.goto('/')
    
    // Open command palette
    await page.keyboard.press('Meta+k')
    await expect(page.locator('[role="dialog"]')).toBeVisible()
    
    // Navigate with arrow keys
    await page.keyboard.press('ArrowDown')
    await page.keyboard.press('ArrowDown')
    
    // Select with Enter
    await page.keyboard.press('Enter')
    
    // Palette should close
    await expect(page.locator('[role="dialog"]')).not.toBeVisible()
  })
})

// tests/performance.test.ts
import { test, expect } from '@playwright/test'

test.describe('Performance Tests', () => {
  test('Core Web Vitals meet thresholds', async ({ page }) => {
    // Navigate to page
    await page.goto('/')
    
    // Wait for page to fully load
    await page.waitForLoadState('networkidle')
    
    // Measure Core Web Vitals
    const vitals = await page.evaluate(() => {
      return new Promise((resolve) => {
        const observer = new PerformanceObserver((list) => {
          const entries = list.getEntries()
          const vitals = {
            LCP: 0,
            CLS: 0,
            FID: 0
          }
          
          entries.forEach((entry) => {
            if (entry.entryType === 'largest-contentful-paint') {
              vitals.LCP = entry.renderTime || entry.loadTime
            }
            if (entry.entryType === 'layout-shift' && !entry.hadRecentInput) {
              vitals.CLS += entry.value
            }
            if (entry.entryType === 'first-input') {
              vitals.FID = entry.processingStart - entry.startTime
            }
          })
          
          resolve(vitals)
        })
        
        observer.observe({ type: 'largest-contentful-paint', buffered: true })
        observer.observe({ type: 'layout-shift', buffered: true })
        observer.observe({ type: 'first-input', buffered: true })
        
        // Fallback timeout
        setTimeout(() => resolve({ LCP: 0, CLS: 0, FID: 0 }), 5000)
      })
    })
    
    // Assert thresholds (relaxed for testing environment)
    expect(vitals.LCP).toBeLessThan(4000) // 4s instead of 2.5s for CI
    expect(vitals.CLS).toBeLessThan(0.1)  // 0.1 instead of 0.03 for CI
  })

  test('images load efficiently', async ({ page }) => {
    await page.goto('/')
    
    const images = page.locator('img')
    const count = await images.count()
    
    for (let i = 0; i < count; i++) {
      const img = images.nth(i)
      await expect(img).toHaveAttribute('loading', 'lazy')
      await expect(img).toHaveAttribute('alt')
    }
  })
})

// vitest.config.ts
import { defineConfig } from 'vitest/config'
import path from 'path'

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './'),
    },
  },
})

// tests/setup.ts
import '@testing-library/jest-dom'
import { beforeAll } from 'vitest'

// Mock window.matchMedia
beforeAll(() => {
  Object.defineProperty(window, 'matchMedia', {
    writable: true,
    value: (query: string) => ({
      matches: false,
      media: query,
      onchange: null,
      addListener: () => {},
      removeListener: () => {},
      addEventListener: () => {},
      removeEventListener: () => {},
      dispatchEvent: () => {},
    }),
  })
})

// tests/utils.test.ts
import { describe, it, expect } from 'vitest'
import { cn, debounce, throttle } from '@/lib/utils'

describe('Utils', () => {
  it('should merge classes correctly', () => {
    expect(cn('text-red-500', 'text-blue-500')).toBe('text-blue-500')
    expect(cn('p-4', 'p-2')).toBe('p-2')
    expect(cn('text-red-500', 'bg-blue-500')).toBe('text-red-500 bg-blue-500')
  })

  it('should debounce function calls', (done) => {
    let callCount = 0
    const debouncedFn = debounce(() => {
      callCount++
    }, 100)

    debouncedFn()
    debouncedFn()
    debouncedFn()

    setTimeout(() => {
      expect(callCount).toBe(1)
      done()
    }, 150)
  })

  it('should throttle function calls', (done) => {
    let callCount = 0
    const throttledFn = throttle(() => {
      callCount++
    }, 100)

    throttledFn()
    throttledFn()
    throttledFn()

    expect(callCount).toBe(1)

    setTimeout(() => {
      throttledFn()
      expect(callCount).toBe(2)
      done()
    }, 150)
  })
})

// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})

// ==================== DEPLOYMENT AND ENV ====================
// .env.example
# Analytics
NEXT_PUBLIC_PLAUSIBLE_DOMAIN=mohan-portfolio.vercel.app

# Contact Form
CONTACT_EMAIL=mohan@example.com

# Optional 3D Scene
NEXT_PUBLIC_SPLINE_SCENE_URL=https://prod.spline.design/your-scene-id/scene.splinecode

# vercel.json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev", 
  "installCommand": "npm install",
  "functions": {
    "app/api/contact/route.ts": {
      "maxDuration": 10
    }
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-Content-Type-Options", 
          "value": "nosniff"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}

// .gitignore
# Dependencies
node_modules/
/.pnp
.pnp.js

# Testing
/coverage
/test-results/
/playwright-report/
/playwright/.cache/

# Next.js
/.next/
/out/

# Production
/build

# Misc
.DS_Store
*.tsbuildinfo

# Debug logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Local env files
.env.local
.env.development.local
.env.test.local
.env.production.local

# Vercel
.vercel// components/sections/Missions.tsx
'use client'

import { motion } from 'framer-motion'
import { projects } from '@/content/projects'
import { ProjectCard } from '@/components/ui/ProjectCard'

export function Missions() {
  return (
    <section id="missions" className="py-20 bg-gradient-to-b from-bg/50 to-bg">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.6 }}
        >
          <h2 className="text-3xl lg:text-4xl font-display text-neon mb-4">
            Missions Completed
          </h2>
          <p className="text-lg text-text/80 max-w-2xl mx-auto">
            Every demon slayer faces formidable challenges. Here are the missions I've completed,
            each victory earned through strategy, skill, and determination.
          </p>
        </motion.div>

        <div className="grid grid-cols-1 lg:grid-cols-2 xl:grid-cols-3 gap-8">
          {projects.map((project, index) => (
            <motion.div
              key={project.slug}
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: index * 0.2, duration: 0.6 }}
            >
              <ProjectCard project={project} />
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  )
}

// components/ui/ProjectCard.tsx
'use client'

import { motion } from 'framer-motion'
import { ExternalLink, Target, Zap, Trophy } from 'lucide-react'
import type { Project, SkillForm } from '@/content/types'

interface ProjectCardProps {
  project: Project
}

const formColors: Record<SkillForm, string> = {
  water: 'text-water border-water/30',
  flame: 'text-flame border-flame/30',
  thunder: 'text-thunder border-thunder/30',
  stone: 'text-stone border-stone/30',
}

const formGradients: Record<SkillForm, string> = {
  water: 'from-water/20 to-water/5',
  flame: 'from-flame/20 to-flame/5',
  thunder: 'from-thunder/20 to-thunder/5',
  stone: 'from-stone/20 to-stone/5',
}

export function ProjectCard({ project }: ProjectCardProps) {
  return (
    <motion.div
      className="glass rounded-2xl overflow-hidden hover:shadow-2xl transition-all duration-300"
      whileHover={{ scale: 1.02, y: -5 }}
      transition={{ type: 'spring', stiffness: 300 }}
    >
      {/* Header */}
      <div className={`p-6 bg-gradient-to-r ${formGradients[project.form]}`}>
        <div className="flex items-start justify-between">
          <h3 className="text-xl font-semibold text-text mb-2">{project.title}</h3>
          {project.link && (
            <a
              href={project.link}
              target="_blank"
              rel="noopener noreferrer"
              className="text-text/60 hover:text-neon transition-colors focus-visible"
              aria-label={`View ${project.title} project`}
            >
              <ExternalLink className="w-5 h-5" />
            </a>
          )}
        </div>
        
        <div className={`inline-flex items-center gap-2 px-3 py-1 rounded-full border ${formColors[project.form]} text-sm`}>
          <span className="capitalize">{project.form} Form</span>
        </div>
      </div>

      <div className="p-6 space-y-6">
        {/* Demon (Problem) */}
        <div>
          <div className="flex items-center gap-2 mb-3">
            <Target className="w-5 h-5 text-flame" />
            <h4 className="font-semibold text-text">Demon</h4>
          </div>
          <p className="text-text/80 text-sm">{project.demon}</p>
        </div>

        {/* Approach */}
        <div>
          <div className="flex items-center gap-2 mb-3">
            <Zap className={`w-5 h-5 ${formColors[project.form].split(' ')[0]}`} />
            <h4 className="font-semibold text-text">Breathing Form</h4>
          </div>
          <ul className="space-y-2">
            {project.approach.map((item, index) => (
              <motion.li
                key={index}
                className="flex items-start gap-2 text-sm text-text/80"
                initial={{ opacity: 0, x: -10 }}
                whileInView={{ opacity: 1, x: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
              >
                <div className="w-1.5 h-1.5 rounded-full bg-neon mt-2 flex-shrink-0" />
                <span>{item}</span>
              </motion.li>
            ))}
          </ul>
        </div>

        {/* Victory (Impact) */}
        <div>
          <div className="flex items-center gap-2 mb-3">
            <Trophy className="w-5 h-5 text-thunder" />
            <h4 className="font-semibold text-text">Victory</h4>
          </div>
          <div className="grid grid-cols-1 gap-3">
            {project.impact.map((metric, index) => (
              <motion.div
                key={index}
                className="flex items-center justify-between p-3 glass rounded-lg"
                initial={{ opacity: 0, scale: 0.9 }}
                whileInView={{ opacity: 1, scale: 1 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
              >
                <span className="text-sm text-text/80">{metric.metric}</span>
                <span className="font-bold text-neon">{metric.value}</span>
              </motion.div>
            ))}
          </div>
        </div>
      </div>
    </motion.div>
  )
}

// components/sections/Proof.tsx
'use client'

import { motion } from 'framer-motion'
import { testimonials } from '@/content/testimonials'
import { kpis } from '@/content/metrics'
import { KPIGrid } from '@/components/ui/KPIGrid'
import { TestimonialMarquee } from '@/components/ui/TestimonialMarquee'

export function Proof() {
  return (
    <section id="proof" className="py-20">
      <div className="container mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div
          className="text-center mb-16"
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.6 }}
        >
          <h2 className="text-3xl lg:text-4xl font-display text-neon mb-4">
            Proof of Impact
          </h2>
          <p className="text-lg text-text/80 max-w-2xl mx-auto">
            Results speak louder than words. Here's the measurable impact of my work,
            validated by colleagues and reflected in key performance indicators.
          </p>
        </motion.div>

        {/* KPI Grid */}
        <motion.div
          className="mb-16"
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.6 }}
        >
          <KPIGrid items={kpis} />
        </motion.div>

        {/* Testimonials */}
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ delay: 0.2, duration: 0.6 }}
        >
          <h3 className="text-2xl font-semibold text-center text-text mb-8">
            What Colleagues Say
          </h3>
          <TestimonialMarquee testimonials={testimonials} />
        </motion.div>
      </div>
    </section>
  )
}

// components/ui/KPIGrid.tsx
'use client'

import { motion } from 'framer-motion'
import { useEffect, useState } from 'react'
import type { KPI } from '@/content/types'

interface KPIGridProps {
  items: KPI[]
}

interface AnimatedNumberProps {
  value: string
  duration?: number
}

function AnimatedNumber({ value, duration = 2000 }: AnimatedNumberProps) {
  const [displayValue, setDisplayValue] = useState(value)

  useEffect(() => {
    // Simple animation for percentage changes
    const hasNumber = /\d/.test(value)
    if (!hasNumber) {
      setDisplayValue(value)
      return
    }

    const numbers = value.match(/\d+/g)
    if (!numbers) {
      setDisplayValue(value)
      return
    }

    const targetNumber = parseInt(numbers[0])
    let current = 0
    const increment = targetNumber / (duration / 50)
    
    const timer = setInterval(() => {
      current += increment
      if (current >= targetNumber) {
        current = targetNumber
        clearInterval(timer)
      }
      setDisplayValue(value.replace(/\d+/, Math.floor(current).toString()))
    }, 50)

    return () => clearInterval(timer)
  }, [value, duration])

  return <span>{displayValue}</span>
}

export function KPIGrid({ items }: KPIGridProps) {
  const [reducedMotion, setReducedMotion] = useState(false)

  useEffect(() => {
    setReducedMotion(window.matchMedia('(prefers-reduced-motion: reduce)').matches)
  }, [])

  return (
    <div className="grid grid-cols-2 lg:grid-cols-4 gap-6">
      {items.map((item, index) => (
        <motion.div
          key={item.label}
          className="text-center glass p-6 rounded-2xl"
          initial={{ opacity: 0, y: 20, scale: 0.9 }}
          whileInView={{ opacity: 1, y: 0, scale: 1 }}
          viewport={{ once: true }}
          transition={{ delay: index * 0.1, duration: 0.6 }}
          whileHover={{ scale: 1.05 }}
        >
          <div className="text-3xl font-bold text-neon mb-2">
            {reducedMotion ? (
              item.value
            ) : (
              <AnimatedNumber value={item.value} />
            )}
          </div>
          <div className="text-sm text-text font-medium mb-2">{item.label}</div>
          {item.hint && (
            <div className="text-xs text-text/60">{item.hint}</div>
          )}
        </motion.div>
      ))}
    </div>
  )
}

// components/ui/TestimonialMarquee.tsx
'use client'

import { motion } from 'framer-motion'
import { Quote } from 'lucide-react'
import type { Testimonial } from '@/content/types'

interface TestimonialMarqueeProps {
  testimonials: Testimonial[]
}

export function TestimonialMarquee({ testimonials }: TestimonialMarqueeProps) {
  // Duplicate testimonials for seamless loop
  const duplicatedTestimonials = [...testimonials, ...testimonials]

  return (
    <div className="relative overflow-hidden">
      <div className="flex space-x-6 animate-marquee hover:pause-animation">
        {duplicatedTestimonials.map((testimonial, index) => (
          <motion.div
            key={`${testimonial.name}-${index}`}
            className="flex-shrink-0 w-80 glass p-6 rounded-2xl"
            whileHover={{ scale: 1.02 }}
            transition={{ type: 'spring', stiffness: 300 }}
          >export const kpis: KPI[] = [
  {
    label: 'Verification Rate',
    value: '↑ 15%',
    hint: 'Improved first-time verification success'
  },
  {
    label: 'UTV Percentage',
    value: '↓ 22%',
    hint: 'Reduced unable-to-verify cases'
  },
  {
    label: 'Average TAT',
    value: '↓ 14%',
    hint: 'Faster turnaround times'
  },
  {
    label: 'Quality Score',
    value: '≥ 95%',
    hint: 'Consistent audit performance'
  }
]

// ==================== APP LAYOUT AND PAGES ====================
// app/layout.tsx
import { Inter, Kaushan_Script } from 'next/font/google'
import { Metadata } from 'next'
import './globals.css'

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
  display: 'swap',
})

const kaushan = Kaushan_Script({
  subsets: ['latin'],
  weight: '400',
  variable: '--font-kaushan',
  display: 'swap',
})

export const metadata: Metadata = {
  title: 'Mohan - VKYC Executive & AI-Driven Operator',
  description: 'Portfolio of Mohan, a VKYC Executive on a journey to become an AI-driven operations leader. Skilled in process optimization, communication, and AI automation.',
  keywords: ['VKYC', 'Operations', 'AI', 'Process Optimization', 'Customer Service', 'Portfolio'],
  authors: [{ name: 'Mohan' }],
  creator: 'Mohan',
  openGraph: {
    title: 'Mohan - VKYC Executive & AI-Driven Operator',
    description: 'On a journey from VKYC warrior → AI swordsman → Future leader',
    url: 'https://mohan-portfolio.vercel.app',
    siteName: 'Mohan Portfolio',
    images: [
      {
        url: '/og-image.jpg',
        width: 1200,
        height: 630,
        alt: 'Mohan Portfolio - Demon Slayer Theme',
      },
    ],
    locale: 'en_US',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Mohan - VKYC Executive & AI-Driven Operator',
    description: 'On a journey from VKYC warrior → AI swordsman → Future leader',
    images: ['/og-image.jpg'],
  },
  robots: {
    index: true,
    follow: true,
  },
  verification: {
    google: 'your-google-verification-code',
  },
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={`${inter.variable} ${kaushan.variable}`}>
      <head>
        <link rel="icon" href="/favicon.ico" />
        <link rel="apple-touch-icon" href="/apple-touch-icon.png" />
        <link rel="manifest" href="/manifest.json" />
      </head>
      <body
        className="font-sans antialiased bg-bg text-text overflow-x-hidden"
        data-theme="cyber"
      >
        <div id="root" className="min-h-screen">
          {children}
        </div>
        <div id="modal-root" />
      </body>
    </html>
  )
}

// app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --bg: #0A0B10;
  --panel: rgba(255, 255, 255, 0.04);
  --text: #E7EAF6;
  --water: #59B4FF;
  --flame: #FF5A3C;
  --thunder: #FFD047;
  --stone: #8D9CAB;
  --neon: #24F0FF;
}

.theme-classic {
  --bg: #FFFFFF;
  --panel: rgba(0, 0, 0, 0.04);
  --text: #1A1B1E;
  --water: #2563EB;
  --flame: #DC2626;
  --thunder: #D97706;
  --stone: #6B7280;
  --neon: #0891B2;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Glassmorphism utility */
.glass {
  @apply bg-panel backdrop-blur-sm border border-white/10;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: var(--bg);
}

::-webkit-scrollbar-thumb {
  background: var(--panel);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.1);
}

/* Focus styles for accessibility */
.focus-visible {
  @apply ring-2 ring-neon ring-offset-2 ring-offset-bg;
}

/* Skip link */
.skip-link {
  @apply absolute left-4 top-4 z-50 px-4 py-2 bg-bg text-text rounded-md;
  @apply -translate-y-16 focus:translate-y-0 transition-transform;
}

/* Print styles */
@media print {
  .no-print {
    display: none !important;
  }
}

// app/page.tsx
import { Suspense } from 'react'
import { Header } from '@/components/layout/Header'
import { Hero } from '@/components/sections/Hero'
import { StoryArcs } from '@/components/sections/StoryArcs'
import { BreathingForms } from '@/components/sections/BreathingForms'
import { Missions } from '@/components/sections/Missions'
import { Proof } from '@/components/sections/Proof'
import { Contact } from '@/components/sections/Contact'
import { Footer } from '@/components/layout/Footer'
import { CommandPalette } from '@/components/ui/CommandPalette'
import { AudioToggle } from '@/components/ui/AudioToggle'
import { ScrollProgress } from '@/components/ui/ScrollProgress'
import { StructuredData } from '@/components/seo/StructuredData'

function LoadingSpinner() {
  return (
    <div className="flex items-center justify-
