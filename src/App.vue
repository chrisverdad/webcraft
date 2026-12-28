<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { motion, AnimatePresence, LayoutGroup } from 'motion-v'
import emblemUrl from '../img/emblem transparent.png'
import logoUrl from '../img/emblem w.png'
import sentryPhase1Url from '../img/sentry/phase 1.jpeg'
import sentryPhase2Url from '../img/sentry/phase 2.jpeg'
import sentryPhase3Url from '../img/sentry/phase 3.jpeg'
import sentryPhase4Url from '../img/sentry/phase 4.jpeg'
import defaultTeamAvatarUrl from '../img/default-team-avatar.svg'

const activeView = ref('home')
const selectedProject = ref(null)
const expandedMember = ref(null)
const mobileMenuOpen = ref(false)
const activeSection = ref('home')
const activeProjectIndex = ref(0)
const portfolioTouchStart = ref(null)
const prefersReducedMotion = ref(
  typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches,
)
let revealObserver = null
let sectionObserver = null
let pendingScroll = null
let pendingSection = null
let previousScrollRestoration = null

const viewPaths = {
  home: '/',
  services: '/services',
  projects: '/projects',
  project: '/project',
  team: '/team',
  contact: '/contact',
}

function viewForPath(pathname) {
  if (pathname.startsWith('/project/')) return { view: 'project', project: pathname.split('/')[2] || null }
  if (pathname === '/services') return { view: 'services', project: null }
  if (pathname === '/projects') return { view: 'projects', project: null }
  if (pathname === '/team') return { view: 'team', project: null }
  if (pathname === '/contact') return { view: 'contact', project: null }
  return { view: 'home', project: null }
}

function pathForState(state, section = null) {
  if (state.view === 'project' && state.project) return `/project/${state.project}`
  const base = viewPaths[state.view] || '/'
  return section && state.view === 'home' ? `${base}#${section}` : base
}

function setupHomeReveal() {
  revealObserver?.disconnect()
  revealObserver = null
  if (typeof window === 'undefined' || prefersReducedMotion.value || activeView.value !== 'home') return
  revealObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        revealObserver?.unobserve(entry.target)
      }
    })
  }, { threshold: 0.14, rootMargin: '0px 0px -8% 0px' })

  document.querySelectorAll('.home-page .home-reveal, .home-page .home-workflow-step').forEach((element) => {
    revealObserver.observe(element)
  })
}

function currentState() {
  return {
    view: activeView.value,
    project: selectedProject.value,
    member: expandedMember.value,
  }
}

function updateCurrentScrollPosition(scrollY) {
  const appView = window.history.state?.appView
  if (!appView) return
  window.history.replaceState(
    { appView: { ...appView, scrollY } },
    '',
    `${window.location.pathname}${window.location.hash}`,
  )
}

function restoreState(state) {
  activeView.value = state.view
  selectedProject.value = state.project
  expandedMember.value = state.member
  mobileMenuOpen.value = false
  pendingScroll = {
    top: typeof state.scrollY === 'number' ? state.scrollY : 0,
    behavior: 'instant',
  }
}

function applyPendingScroll() {
  if (pendingSection && activeView.value === 'home') {
    const section = pendingSection
    pendingSection = null
    pendingScroll = null
    const scrollY = scrollToSection(section)
    if (typeof scrollY === 'number') updateCurrentScrollPosition(scrollY)
  } else if (pendingScroll) {
    const { top, behavior } = pendingScroll
    pendingScroll = null
    window.scrollTo({ top, behavior })
  }
}

function initializeMountedView() {
  nextTick(() => {
    setupHomeReveal()
    setupSectionObserver()
    applyPendingScroll()
  })
}

function navigateTo(view, section = null) {
  const viewChanged = activeView.value !== view
  const nextState = { view, project: null, member: expandedMember.value }
  history.replaceState({ appView: { ...currentState(), scrollY: window.scrollY } }, '', `${window.location.pathname}${window.location.hash}`)
  activeView.value = nextState.view
  selectedProject.value = nextState.project
  mobileMenuOpen.value = false
  activeSection.value = view
  history.pushState({ appView: { ...nextState, scrollY: 0 } }, '', pathForState(nextState, section))
  pendingSection = section
  pendingScroll = section ? null : { top: 0, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' }
  if (!viewChanged) nextTick(applyPendingScroll)
}

const team = [
  {
    id: 'member-01',
    name: 'RYAN',
    role: 'Team Leader / Graphics Designer',
    bio: 'Leads the team and oversees project direction while creating compelling visual designs, graphics, and creative assets that establish each project’s identity.'
  },
  {
    id: 'member-02',
    name: 'MELVY',
    role: 'Documentation / QA',
    bio: 'Coordinates project requirements, manages documentation, monitors progress, and performs quality assurance to ensure every deliverable meets the expected standards.'
  },
  {
    id: 'member-03',
    name: 'CYRIL',
    role: 'Developer',
    bio: 'Develops and implements website features, builds functional interfaces, and ensures that each solution works smoothly and reliably.'
  },
  {
    id: 'member-04',
    name: 'CHRISTIAN',
    role: 'Developer',
    bio: 'Transforms designs and project requirements into responsive, interactive web experiences while maintaining clean code, usability, and performance.'
  },
];

const projects = [
  {
    id: 'project-01',
    number: '01',
    name: 'PROJECT ALPHA',
    category: 'Business Website / Concept',
    status: 'PROJECT SLOT AVAILABLE',
    short: 'A space for a future business website showcase.',
    cover: 'https://images.unsplash.com/photo-1497366754035-f200968a6e72?auto=format&fit=crop&w=1400&q=85',
    overview: 'This project slot is reserved for a completed WebCraft Studio website. Replace this introduction and imagery with the real client brief, goals, and final result.',
    accent: '01 / DISCOVER',
    phases: [
      { title: 'Discovery & Planning', period: 'PHASE 01', description: 'Understand the client, audience, goals, and project requirements. Define the sitemap and overall direction.', image: 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=1200&q=85' },
      { title: 'UI/UX & Visual Design', period: 'PHASE 02', description: 'Develop wireframes, page layouts, visual identity, and responsive interface concepts.', image: 'https://images.unsplash.com/photo-1559028006-448665bd7c7f?auto=format&fit=crop&w=1200&q=85' },
      { title: 'Development', period: 'PHASE 03', description: 'Build the frontend, implement required functionality, and connect the necessary integrations.', image: 'https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=1200&q=85' },
      { title: 'Testing & Launch', period: 'PHASE 04', description: 'Test across devices, refine performance, resolve issues, and prepare the website for deployment.', image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=1200&q=85' },
    ],
  },
  {
    id: 'project-02',
    number: '02',
    name: 'PROJECT NOVA',
    category: 'Landing Page / Concept',
    status: 'PROJECT SLOT AVAILABLE',
    short: 'A future landing page with a strong digital identity.',
    cover: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=1400&q=85',
    overview: 'A placeholder for a future landing page project. Add the real project purpose, design decisions, features, and measurable outcomes when ready.',
    accent: '02 / CREATE',
    phases: [
      { title: 'Brief & Strategy', period: 'PHASE 01', description: 'Gather requirements, identify the target audience, and establish the landing page conversion goals.', image: 'https://images.unsplash.com/photo-1553877522-43269d4ea984?auto=format&fit=crop&w=1200&q=85' },
      { title: 'Structure & Prototype', period: 'PHASE 02', description: 'Map the content hierarchy and create wireframes and interactive design directions.', image: 'https://images.unsplash.com/photo-1586717791821-3f44a563fa4c?auto=format&fit=crop&w=1200&q=85' },
      { title: 'Build & Integrate', period: 'PHASE 03', description: 'Develop the responsive page, add interactions, and integrate forms or external services.', image: 'https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&q=85' },
      { title: 'Review & Delivery', period: 'PHASE 04', description: 'Review content and responsiveness, test functionality, and deliver the final experience.', image: 'https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1200&q=85' },
    ],
  },
  {
    id: 'project-03',
    number: '03',
    name: 'SENTRY CCTV',
    category: 'Creative Platform / Concept',
    status: 'PROJECT SLOT AVAILABLE',
    short: 'A creative platform for showcasing CCTV solutions.',
    cover: sentryPhase4Url,
    accent: '03 / LAUNCH',
    phases: [
      { title: 'CANVA PLANNING', period: 'PHASE 01', description: "Mapped out the ideal website concept by organizing the project's goals, visual direction, content requirements, and intended user journey. Canva was used to explore initial layout ideas, establish the visual direction, and create a clear foundation for the website before moving into detailed design.", image: sentryPhase1Url },
      { title: 'FIGMA PROTOTYPING', period: 'PHASE 02', description: "Translated the initial concept into a detailed website prototype using Figma. This phase focused on designing the website's pages, defining its layouts, and establishing navigation interactions to visualize how users would experience and move through the platform before development.", image: sentryPhase2Url },
      { title: 'DEVELOPMENT', period: 'PHASE 03', description: "Transformed the approved Figma design into a functional website through coding and implementation. This stage focused on building the interface, implementing the planned layouts and interactions, ensuring responsive behavior, and refining the website's functionality across different devices.", image: sentryPhase3Url },
      { title: 'DEPLOYMENT', period: 'PHASE 04', description: 'Prepared and deployed the completed website using Vercel, making the project accessible online. This final stage involved preparing the production build, configuring the deployment, and verifying that the website was properly published and accessible to users.', image: sentryPhase4Url },
    ],
  },
]

const services = [
  { number: '01', title: 'Website Design', description: 'Modern, professional, and visually engaging website experiences shaped around your brand and your audience.', items: ['Website layout & visual design', 'UI/UX design and planning', 'Branding, colors & typography', 'Responsive desktop, tablet & mobile design', 'Website graphics & visual elements'] },
  { number: '02', title: 'Website Development', description: 'Functional, responsive, and user-friendly websites built around your business requirements.', items: ['Custom website creation', 'Business & corporate websites', 'Landing page development', 'Feature & functionality integration', 'Contact forms & inquiry systems', 'Social media integration', 'Testing & deployment'] },
  { number: '03', title: 'Maintenance & Support', description: 'Reliable ongoing care to help keep your website updated, secure, and working smoothly.', items: ['Website & content updates', 'Text, image & information updates', 'Troubleshooting & bug fixing', 'Performance monitoring & optimization', 'Security & software updates', 'Regular website backups', 'Technical support'] },
]

const currentProject = computed(() => projects.find(project => project.id === selectedProject.value) || null)
const activePortfolioProject = computed(() => projects[activeProjectIndex.value] || projects[0])

function previousProject() {
  activeProjectIndex.value = (activeProjectIndex.value - 1 + projects.length) % projects.length
}

function nextProject() {
  activeProjectIndex.value = (activeProjectIndex.value + 1) % projects.length
}

function handlePortfolioKeydown(event) {
  if (event.key === 'ArrowLeft') previousProject()
  if (event.key === 'ArrowRight') nextProject()
}

function handlePortfolioTouchStart(event) {
  portfolioTouchStart.value = event.changedTouches?.[0]?.clientX ?? null
}

function handlePortfolioTouchEnd(event) {
  if (portfolioTouchStart.value === null) return
  const endX = event.changedTouches?.[0]?.clientX
  if (typeof endX !== 'number') return
  const distance = endX - portfolioTouchStart.value
  if (Math.abs(distance) > 48) distance > 0 ? previousProject() : nextProject()
  portfolioTouchStart.value = null
}

function openProject(id) {
  const viewChanged = activeView.value !== 'project' || selectedProject.value !== id
  const fromView = activeView.value
  history.replaceState({ appView: { ...currentState(), scrollY: window.scrollY } }, '', `${window.location.pathname}${window.location.hash}`)
  selectedProject.value = id
  activeView.value = 'project'
  mobileMenuOpen.value = false
  const nextState = currentState()
  history.pushState({ appView: { ...nextState, fromView } }, '', pathForState(nextState))
  pendingSection = null
  pendingScroll = { top: 0, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' }
  if (!viewChanged) nextTick(applyPendingScroll)
}
function goTo(view) {
  navigateTo(view)
}
function goToSection(section) {
  mobileMenuOpen.value = false
  if (section === 'team') {
    goTo('team')
    return
  }
  if (section === 'contact') {
    if (activeView.value !== 'home') {
      goTo('contact')
      return
    }
  }
  if (activeView.value !== 'home') {
    navigateTo('home', section)
  } else {
    const currentPath = `${window.location.pathname}${window.location.hash}`
    const nextPath = pathForState(currentState(), section)
    const previousScrollY = window.scrollY
    if (currentPath !== nextPath) {
      history.replaceState({ appView: { ...currentState(), scrollY: previousScrollY } }, '', currentPath)
    }
    const scrollY = scrollToSection(section)
    if (currentPath !== nextPath) {
      history.pushState({ appView: { ...currentState(), scrollY: scrollY ?? window.scrollY } }, '', nextPath)
    } else if (typeof scrollY === 'number') {
      updateCurrentScrollPosition(scrollY)
    }
  }
}

function scrollToSection(section) {
  const target = document.getElementById(section)
  if (!target) return null
  const headerOffset = 92
  const top = Math.max(0, target.getBoundingClientRect().top + window.scrollY - headerOffset)
  window.scrollTo({ top, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' })
  activeSection.value = section
  return top
}

function setupSectionObserver() {
  if (typeof window === 'undefined') return
  sectionObserver?.disconnect()
  if (activeView.value !== 'home') return

  sectionObserver = new IntersectionObserver((entries) => {
    const visible = entries
      .filter((entry) => entry.isIntersecting)
      .sort((a, b) => b.intersectionRatio - a.intersectionRatio)[0]
    if (visible?.target?.id) activeSection.value = visible.target.id
  }, { rootMargin: '-18% 0px -58% 0px', threshold: [0.05, 0.25, 0.5] })

  ;['home', 'about', 'services', 'process', 'projects', 'contact'].forEach((id) => {
    const section = document.getElementById(id)
    if (section) sectionObserver.observe(section)
  })
}
function backToProjects() {
  if (window.history.state?.appView?.fromView === 'projects') {
    window.history.back()
  } else {
    navigateTo('projects')
  }
}
function goBack() {
  if (expandedMember.value) {
    expandedMember.value = null
  } else {
    navigateTo('home')
  }
}
function toggleMember(id) {
  if (expandedMember.value === id) {
    expandedMember.value = null
  } else {
    expandedMember.value = id
  }
}

function handleBrowserPopState() {
  const routeState = viewForPath(window.location.pathname)
  const state = window.history.state?.appView || {}
  const viewChanged = activeView.value !== routeState.view || selectedProject.value !== routeState.project
  pendingSection = null
  restoreState({ ...state, ...routeState })
  const section = window.location.hash.slice(1)
  if (routeState.view === 'home' && section && typeof state.scrollY !== 'number') {
    pendingSection = section
  }
  if (!viewChanged) {
    nextTick(applyPendingScroll)
  }
}

onMounted(() => {
  previousScrollRestoration = window.history.scrollRestoration
  window.history.scrollRestoration = 'manual'
  const routeState = viewForPath(window.location.pathname)
  activeView.value = routeState.view
  selectedProject.value = routeState.project
  const initialState = { ...currentState(), scrollY: 0 }
  window.history.replaceState({ appView: initialState }, '', window.location.pathname + window.location.hash)
  window.addEventListener('popstate', handleBrowserPopState)
  nextTick(() => {
    const section = window.location.hash.slice(1)
    if (activeView.value === 'home' && section) {
      const scrollY = scrollToSection(section)
      if (typeof scrollY === 'number') updateCurrentScrollPosition(scrollY)
    }
  })
})

onBeforeUnmount(() => {
  if (previousScrollRestoration !== null) {
    window.history.scrollRestoration = previousScrollRestoration
  }
  window.removeEventListener('popstate', handleBrowserPopState)
  revealObserver?.disconnect()
  sectionObserver?.disconnect()
})

</script>

<template>
  <div class="site-shell">
    <img :src="emblemUrl" alt="" aria-hidden="true" class="global-watermark" />
    <div class="ambient ambient-one"></div>
    <div class="ambient ambient-two"></div>

    <header class="topbar" :class="{ 'home-topbar': activeView === 'home' }">
      <div class="header-inner">
        <a class="brand" href="#" @click.prevent="goTo('home')" aria-label="WebCraft Studio home">
          <img :src="logoUrl" alt="WebCraft Studio" class="brand-logo" />
          <span class="brand-name"><span>WebCraft</span> <span>Studio</span></span>
        </a>
        <nav class="desktop-nav" aria-label="Main navigation">
          <button v-for="item in [{label:'Home',section:'home'},{label:'About',section:'about'},{label:'Services',section:'services'},{label:'Process',section:'process'},{label:'Projects',section:'projects'},{label:'Team',section:'team'},{label:'Contact Us',section:'contact'}]" :key="item.section" :class="{ active: activeView === 'home' ? activeSection === item.section : (item.section === 'team' && activeView === 'team') || (item.section === 'projects' && activeView === 'projects') || (item.section === 'projects' && activeView === 'project') || (item.section === 'services' && activeView === 'services') || (item.section === 'contact' && activeView === 'contact') || (item.section === 'home' && activeView === 'home') }" @click="goToSection(item.section)">{{ item.label }}</button>
        </nav>
        <button class="nav-cta" @click="goToSection('contact')">LET'S TALK <span>↗</span></button>
        <button class="mobile-menu-button" type="button" :aria-expanded="mobileMenuOpen" aria-controls="mobile-navigation" aria-label="Toggle navigation" @click="mobileMenuOpen = !mobileMenuOpen">
          <span></span><span></span>
        </button>
      </div>
      <AnimatePresence>
        <motion.nav v-if="mobileMenuOpen" id="mobile-navigation" class="mobile-nav" aria-label="Mobile navigation" :initial="{opacity:0,y:-8}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-8}" :transition="{duration:prefersReducedMotion ? 0 : .2}">
          <button v-for="item in [{label:'Home',section:'home'},{label:'About',section:'about'},{label:'Services',section:'services'},{label:'Process',section:'process'},{label:'Projects',section:'projects'},{label:'Team',section:'team'},{label:'Contact Us',section:'contact'}]" :key="item.section" :class="{ active: activeView === 'home' ? activeSection === item.section : (item.section === 'team' && activeView === 'team') || (item.section === 'projects' && activeView === 'projects') || (item.section === 'projects' && activeView === 'project') || (item.section === 'services' && activeView === 'services') || (item.section === 'contact' && activeView === 'contact') || (item.section === 'home' && activeView === 'home') }" @click="goToSection(item.section)">{{ item.label }}</button>
          <button class="mobile-talk" @click="goToSection('contact')">LET'S TALK ↗</button>
        </motion.nav>
      </AnimatePresence>
    </header>

    <main>
      <LayoutGroup>
      <AnimatePresence mode="wait">
        <motion.section v-if="activeView === 'home'" key="home" class="page-view home-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <section id="home" class="hero home-hero">
            <div class="home-hero-inner section-wrap">
              <div class="eyebrow home-reveal"><span class="pulse-dot"></span> INDEPENDENT DIGITAL STUDIO <span class="eyebrow-line"></span> EST. 2026</div>
              <h1 class="home-reveal"><span>WE BUILD</span><span>THE <em>WEB</em></span><span>DIFFERENT<span class="green-dot">.</span></span></h1>
              <div class="home-hero-stage">
                <div class="home-hero-copy home-reveal">
                  <p>We turn ideas into meaningful digital experiences. From first sketch to final launch, we design, develop, and maintain websites built to move businesses forward.</p>
                  <div class="hero-actions">
                    <button class="button-primary" @click="goTo('projects')">EXPLORE OUR WORK <span>↗</span></button>
                    <button class="button-quiet" @click="goTo('services')">WHAT WE DO <span>↓</span></button>
                  </div>
                </div>
              </div>
              <div class="hero-bottom home-reveal"><span>SCROLL TO EXPLORE</span><span class="scroll-line"></span><span>PHILIPPINES / AVAILABLE FOR PROJECTS</span></div>
            </div>
          </section>

          <section id="about" class="intro home-intro section-wrap home-reveal">
            <div class="section-kicker">[ 01 / THE STUDIO ]</div>
            <div class="intro-content">
              <h2>GOOD IDEAS<br />DESERVE A <em>GREAT</em><br />DIGITAL HOME.</h2>
              <div class="intro-text">
                <p>WebCraft Studio is a website design and development team providing creative and technical solutions for businesses looking to establish, strengthen, and maintain their online presence.</p>
                <p>We bring modern design, functional development, and ongoing website support together to create digital experiences that represent your brand and meet your business needs.</p>
                <button class="text-link" @click="goTo('team')">MEET THE TEAM <span>↗</span></button>
              </div>
            </div>
          </section>

          <section id="services" class="home-services home-section-light home-reveal">
            <div class="section-wrap">
              <div class="section-heading service-section-heading">
                <div>
                  <div class="section-kicker">[ 02 / WHAT WE DO ]</div>
                  <h2>My <em>Services</em></h2>
                </div>
                <p>WebCraft delivers design, development, and ongoing support for digital experiences that feel clear, modern, and built to last.</p>
              </div>
              <div class="home-service-grid">
                <article v-for="(service, index) in services" :key="service.number" class="home-service-card" :style="{ '--card-index': index }">
                  <span class="home-service-number">{{ service.number }}</span>

                  <div v-if="index === 0" class="service-mockup mockup-design" aria-label="Website design preview">
                    <div class="design-wireframe">
                      <span></span><span></span><span></span><span></span>
                    </div>
                    <div class="design-browser browser-shell">
                      <div class="browser-chrome"><i></i><i></i><i></i><span></span></div>
                      <div class="design-site">
                        <b>VISION</b>
                        <strong>Ideas into<br />impact.</strong>
                        <div class="design-site-grid"><i></i><i></i><i></i></div>
                      </div>
                    </div>
                    <div class="design-phone">
                      <div class="phone-speaker"></div>
                      <div class="phone-screen"><b></b><strong></strong><span></span><span></span></div>
                    </div>
                  </div>

                  <div v-else-if="index === 1" class="service-mockup mockup-development" aria-label="Website development preview">
                    <div class="development-browser browser-shell">
                      <div class="browser-chrome"><i></i><i></i><i></i><span></span></div>
                      <div class="development-site">
                        <nav><b>STUDIO</b><span>Work</span><span>About</span></nav>
                        <div class="development-copy"><small>CREATIVE DIGITAL</small><strong>Built for<br />what's next.</strong></div>
                        <div class="development-orbit"></div>
                      </div>
                    </div>
                    <div class="development-phone">
                      <div class="phone-speaker"></div>
                      <div class="development-mobile-site">
                        <b>STUDIO</b>
                        <strong>Build<br />forward.</strong>
                        <i></i>
                      </div>
                    </div>
                    <div class="development-tab"></div>
                  </div>

                  <div v-else class="service-mockup mockup-support" aria-label="Website analytics and monitoring preview">
                    <div class="support-dashboard">
                      <aside>
                        <b>W.</b>
                        <i></i><i></i><i></i><i></i>
                      </aside>
                      <div class="support-main">
                        <header><strong>Overview</strong><span>Live</span></header>
                        <div class="support-metrics">
                          <div><small>Performance</small><strong>98</strong><span>+12%</span></div>
                          <div><small>Visitors</small><strong>24.8k</strong><span>+8%</span></div>
                        </div>
                        <div class="support-chart">
                          <div class="chart-bars"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
                          <div class="chart-line"></div>
                        </div>
                      </div>
                    </div>
                    <div class="support-status">
                      <i></i><span><small>Status</small><strong>All systems operational</strong></span>
                    </div>
                  </div>

                  <div class="home-service-content">
                    <h3>{{ service.title }}</h3>
                    <p>{{ service.description }}</p>
                  </div>
                  <button class="home-service-arrow" type="button" @click="goTo('services')" :aria-label="'View ' + service.title">
                    ↗
                  </button>
                </article>
              </div>
            </div>
          </section>

          <section id="process" class="home-workflow home-reveal">
            <div class="section-wrap">
              <div class="section-heading">
                <div><div class="section-kicker">[ 03 / HOW WE WORK ]</div><h2>FROM IDEA<br /><em>TO EXPERIENCE.</em></h2></div>
                <p class="home-workflow-lead">A considered process for design, development, and ongoing support.</p>
              </div>
              <div class="home-workflow-track">
                <article v-for="(step, index) in [
                  { number: '01', title: 'Discover', text: 'Understand the client, audience, goals, and project requirements.' },
                  { number: '02', title: 'Design', text: 'Shape the interface, visual direction, structure, and user experience.' },
                  { number: '03', title: 'Develop', text: 'Build responsive, functional experiences around the approved design.' },
                  { number: '04', title: 'Launch', text: 'Test across devices, refine performance, and prepare for delivery.' }
                ]" :key="step.number" class="home-workflow-step" :style="{ '--step-index': index }">
                  <div class="process-visual" :class="'process-visual-' + (index + 1)">
                    <template v-if="index === 0">
                      <div class="process-moodboard">
                        <img :src="sentryPhase1Url" alt="Project planning and discovery preview" loading="lazy" width="1200" height="800" />
                        <span>GOALS</span><i></i><i></i>
                      </div>
                    </template>
                    <template v-else-if="index === 1">
                      <div class="process-design-board">
                        <img :src="sentryPhase2Url" alt="UI/UX design and wireframe preview" loading="lazy" width="1200" height="800" />
                        <div class="process-wireframe"><b></b><b></b><b></b></div>
                      </div>
                    </template>
                    <template v-else-if="index === 2">
                      <div class="process-code-window">
                        <div class="process-code-chrome"><i></i><i></i><i></i><span>WebCraft.vue</span></div>
                        <div class="process-code-lines"><i></i><i></i><i></i><i></i><i></i></div>
                        <img :src="sentryPhase3Url" alt="Responsive website development preview" loading="lazy" width="1200" height="800" />
                      </div>
                    </template>
                    <template v-else>
                      <div class="process-launch-window">
                        <div class="process-launch-desktop"><img :src="sentryPhase4Url" alt="Finished website desktop preview" loading="lazy" width="1200" height="800" /></div>
                        <div class="process-launch-phone"><img :src="sentryPhase4Url" alt="Finished website mobile preview" loading="lazy" width="1200" height="800" /></div>
                      </div>
                    </template>
                  </div>
                  <div class="process-card-meta">
                    <span class="home-workflow-number">{{ step.number }}</span>
                  </div>
                  <h3>{{ step.title }}</h3>
                  <p>{{ step.text }}</p>
                </article>
              </div>
            </div>
          </section>

          <section id="projects" class="home-projects home-reveal">
            <div class="section-wrap">
              <div class="section-heading portfolio-section-heading">
                <div>
                  <div class="section-kicker">[ 04 / SELECTED WORK ]</div>
                  <h2>Made to<br /><em>make an impact.</em></h2>
                </div>
                <button class="text-link" @click="goTo('projects')">SEE ALL PROJECTS <span>↗</span></button>
              </div>
              <div
                class="portfolio-carousel"
                role="region"
                aria-label="Selected projects carousel"
                tabindex="0"
                @keydown="handlePortfolioKeydown"
                @touchstart="handlePortfolioTouchStart"
                @touchend="handlePortfolioTouchEnd"
              >
                <div class="portfolio-controls" aria-label="Project carousel controls">
                  <span class="portfolio-counter">{{ String(activeProjectIndex + 1).padStart(2, '0') }} / {{ String(projects.length).padStart(2, '0') }}</span>
                  <div>
                    <button type="button" class="portfolio-arrow" @click="previousProject" aria-label="Previous project">←</button>
                    <button type="button" class="portfolio-arrow" @click="nextProject" aria-label="Next project">→</button>
                  </div>
                </div>
                <div class="portfolio-previews">
                  <button type="button" class="portfolio-preview portfolio-preview-main" @click="openProject(activePortfolioProject.id)" :aria-label="'View ' + activePortfolioProject.name">
                    <motion.img :layoutId="activePortfolioProject.id + '-main'" :src="activePortfolioProject.cover" :alt="activePortfolioProject.name + ' main preview'" loading="lazy" decoding="async" />
                    <span>MAIN PREVIEW</span>
                  </button>
                  <button type="button" class="portfolio-preview portfolio-preview-secondary" @click="openProject(activePortfolioProject.id)" :aria-label="'View ' + activePortfolioProject.name + ' phase preview'">
                    <motion.img :layoutId="activePortfolioProject.id + '-detail'" :src="activePortfolioProject.phases[1]?.image || activePortfolioProject.cover" :alt="activePortfolioProject.name + ' alternate preview'" loading="lazy" decoding="async" />
                    <span>PROJECT DETAIL</span>
                  </button>
                </div>
                <div class="portfolio-project-info">
                  <div class="portfolio-tags">
                    <span v-for="tag in activePortfolioProject.category.split(' / ')" :key="tag">{{ tag }}</span>
                  </div>
                  <div>
                    <h3>{{ activePortfolioProject.name }}</h3>
                    <p>{{ activePortfolioProject.short }}</p>
                  </div>
                  <button type="button" class="portfolio-project-link" @click="openProject(activePortfolioProject.id)" :aria-label="'Open ' + activePortfolioProject.name">↗</button>
                </div>
              </div>
            </div>
          </section>

          <section id="trust" class="commitment home-trust home-reveal">
            <div class="section-wrap">
              <div class="section-kicker">[ 05 / OUR COMMITMENT ]</div>
              <h2>NOT JUST A WEBSITE.<br /><em>A LONG-TERM PARTNER.</em></h2>
              <div class="home-trust-grid">
                <p>We are committed to reliable, creative, and professional website services that help businesses grow digitally. From initial design and development to continuous maintenance and support, we focus on quality solutions and long-term value.</p>
                <blockquote>“LET'S BUILD, IMPROVE, AND MAINTAIN YOUR DIGITAL PRESENCE TOGETHER.”</blockquote>
              </div>
            </div>
          </section>

          <section id="contact" class="home-contact home-reveal">
            <div class="section-wrap home-contact-inner">
              <div><div class="section-kicker">[ 06 / LET'S WORK TOGETHER ]</div><h2>HAVE AN IDEA?<br /><em>LET'S BUILD IT.</em></h2></div>
              <div class="home-contact-copy">
                <p>Tell us what you're imagining. We'd love to help you design, develop, or maintain your next digital experience.</p>
                <a class="button-primary" href="mailto:hello@webcraftstudio.com">GET IN TOUCH <span>↗</span></a>
              </div>
            </div>
          </section>
        </motion.section>

        <motion.section v-else-if="activeView === 'services'" key="services" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <div class="section-wrap inner-hero"><div class="section-kicker">[ 01 / OUR CAPABILITIES ]</div><h1>WHAT WE<br /><em>BRING TO THE WEB.</em></h1><p>Creative thinking meets technical execution. Explore the services that take your online presence from an idea to an experience.</p></div>
          <div class="section-wrap service-list">
            <article v-for="service in services" :key="service.number" class="service-row">
              <div class="service-row-top"><span>{{ service.number }} / 03</span><span>WEBCRAFT STUDIO</span></div>
              <div class="service-row-main"><h2>{{ service.title }}</h2><div><p>{{ service.description }}</p><ul><li v-for="item in service.items" :key="item">{{ item }}</li></ul></div></div>
            </article>
          </div>
          <section class="section-wrap service-end"><h2>HAVE SOMETHING<br /><em>IN MIND?</em></h2><button class="button-primary" @click="goTo('contact')">START A CONVERSATION ↗</button></section>
        </motion.section>

        <motion.section v-else-if="activeView === 'projects'" key="projects" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <div class="section-wrap inner-hero"><div class="section-kicker">[ 02 / THE PORTFOLIO ]</div><h1>SELECTED<br /><em>PROJECTS.</em></h1><p>A preview of what's possible. These three spaces are ready for the real WebCraft Studio projects.</p><div class="placeholder-note"><span class="pulse-dot"></span> PROJECT PREVIEWS ARE TEMPORARY PLACEHOLDERS</div></div>
          <div class="section-wrap project-grid project-grid-page">
            <article v-for="project in projects" :key="project.id" class="project-card" :class="{ 'sentry-project-card': project.id === 'project-03' }">
              <div class="project-image-wrap" @click="openProject(project.id)">
                <motion.img :layoutId="project.id" :src="project.cover" :alt="project.name + ' preview'" class="project-image" loading="lazy" decoding="async" />
                <span class="image-open">↗</span><span class="image-index">{{ project.number }} / 03</span>
              </div>
              <div class="project-meta"><div><span>{{ project.category }}</span><h3>{{ project.name }}</h3></div><span class="project-status">{{ project.status }}</span></div>
              <p class="project-short">{{ project.short }}</p>
              <button class="outline-button" @click="openProject(project.id)">VIEW THE PROJECT <span>↗</span></button>
            </article>
          </div>
        </motion.section>

        <motion.section v-else-if="activeView === 'project' && currentProject" :key="currentProject.id" class="page-view inner-page project-detail" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <div class="section-wrap detail-top"><button class="back-link" @click="backToProjects">← BACK TO PROJECTS</button><span>{{ currentProject.number }} / 03 — PROJECT CASE STUDY</span></div>
          <div class="section-wrap detail-hero">
            <div class="section-kicker">[ {{ currentProject.accent }} ]</div><h1>{{ currentProject.name }}<em>.</em></h1><p>{{ currentProject.overview }}</p>
            <div class="detail-cover" :class="{ 'sentry-detail-cover': currentProject.id === 'project-03' }"><motion.img :layoutId="currentProject.id" :src="currentProject.cover" :alt="currentProject.name + ' project cover'" /></div>
            <div class="detail-cover-caption"><span>{{ currentProject.category }}</span><span>CASE STUDY / PLACEHOLDER</span></div>
          </div>
          <section class="section-wrap timeline-section">
            <div class="section-heading"><div><div class="section-kicker">[ PROJECT DEVELOPMENT ]</div><h2>FROM FIRST THOUGHT<br /><em>TO FINAL FORM.</em></h2></div><p>Each project moves through a considered process. Replace the sample visuals and descriptions below with the actual milestones as the work progresses.</p></div>
            <div class="timeline">
              <article v-for="(phase, index) in currentProject.phases" :key="phase.period" class="timeline-item">
                <div class="timeline-marker"><span>{{ phase.period }}</span><i></i></div>
                <div class="timeline-content"><div><span class="phase-count">0{{ index + 1 }} / 04</span><h3>{{ phase.title }}</h3><p>{{ phase.description }}</p></div><div class="phase-image" :class="{ 'sentry-phase-image': currentProject.id === 'project-03' }"><img :src="phase.image" :alt="phase.title + ' visual'" loading="lazy" /><span>{{ currentProject.id === 'project-03' && index === 3 ? 'DEPLOYED' : 'PHASE VISUAL / REPLACE IMAGE' }}</span></div></div>
              </article>
            </div>
          </section>
          <section class="section-wrap detail-footer"><span>END OF CASE STUDY / {{ currentProject.number }}</span><button class="button-primary" @click="backToProjects">EXPLORE MORE PROJECTS ↗</button></section>
        </motion.section>

        <motion.section v-else-if="activeView === 'team'" key="team" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <section class="team-introduction">
            <div class="section-wrap inner-hero">
              <button v-if="expandedMember" class="back-link team-back" type="button" @click="goBack">← BACK TO TEAM</button>
              <div class="section-kicker">[ 03 / THE PEOPLE ]</div>
              <h1>SMALL TEAM.<br /><em>BIG IDEAS.</em></h1>
              <p>Four perspectives, one shared goal: creating thoughtful digital experiences. Meet the people behind WebCraft Studio.</p>
            </div>
          </section>
          <section class="team-members-section">
            <div class="section-wrap team-grid">
              <article v-for="member in team" :key="member.id" class="team-card" :class="{ 'is-expanded': expandedMember === member.id }" @click="toggleMember(member.id)">
                <div class="member-visual"><motion.div :layoutId="member.id" class="member-monogram"><img :src="member.photo || defaultTeamAvatarUrl" :alt="member.photo ? `${member.name} profile photo` : ''" class="member-avatar-image" /></motion.div><span class="member-expand">{{ expandedMember === member.id ? '−' : '+' }}</span></div>
                <div class="member-info"><span>{{ member.role }}</span><h2>{{ member.name }}</h2><AnimatePresence><motion.p v-if="expandedMember === member.id" :initial="{opacity:0,height:0}" :animate="{opacity:1,height:'auto'}" :exit="{opacity:0,height:0}" class="member-bio">{{ member.bio }}</motion.p></AnimatePresence><div class="member-bottom"><span>WEBCRAFT STUDIO</span><span>↗</span></div></div>
              </article>
            </div>
          </section>
          <section class="team-culture-section">
            <div class="section-wrap team-culture-inner">
              <div class="section-kicker">[ FOUR PERSPECTIVES ]</div>
              <h2>ONE COLLABORATIVE<br /><em>PROCESS.</em></h2>
              <div class="team-note">FOUR ROLES. ONE COLLABORATIVE PROCESS. <span>THE NAMES ABOVE ARE EDITABLE PLACEHOLDERS.</span></div>
            </div>
          </section>
          <section class="team-collaboration-section">
            <div class="section-wrap team-collaboration-inner">
              <p>Have an idea that needs a thoughtful team?</p>
              <button class="button-primary" type="button" @click="goTo('contact')">START A CONVERSATION <span>↗</span></button>
            </div>
          </section>
        </motion.section>

        <motion.section v-else-if="activeView === 'contact'" key="contact" class="page-view inner-page contact-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}" @vue:mounted="initializeMountedView">
          <div class="section-wrap contact-content"><div class="section-kicker">[ 04 / LET'S WORK TOGETHER ]</div><h1>HAVE AN IDEA?<br /><em>LET'S BUILD IT.</em></h1><p>Tell us what you're imagining. We'd love to help you design, develop, or maintain your next digital experience.</p><a class="button-primary contact-mail" href="mailto:hello@webcraftstudio.com">GET IN TOUCH <span>↗</span></a><span class="contact-placeholder">REPLACE WITH YOUR OFFICIAL EMAIL / SOCIAL LINKS</span></div>
        </motion.section>
      </AnimatePresence>
      </LayoutGroup>
    </main>

    <footer class="footer">
      <div class="footer-main"><a class="brand footer-brand" href="#" @click.prevent="activeView === 'home' ? goToSection('home') : goTo('home')" aria-label="WebCraft Studio home"><img :src="logoUrl" alt="WebCraft Studio" class="brand-logo" /><span class="brand-name"><span>WebCraft</span> <span>Studio</span></span></a><nav v-if="activeView === 'home'" class="footer-nav" aria-label="Homepage navigation"><button v-for="item in [{label:'About',section:'about'},{label:'Services',section:'services'},{label:'Process',section:'process'},{label:'Projects',section:'projects'},{label:'Team',section:'team'},{label:'Contact',section:'contact'}]" :key="item.section" @click="goToSection(item.section)">{{ item.label }}</button></nav><button class="footer-top" @click="activeView === 'home' ? goToSection('home') : goTo('home')">BACK TO TOP ↑</button></div>
      <div class="footer-bottom"><span>© 2026 WEBCRAFT STUDIO. ALL RIGHTS RESERVED.</span><span>MADE WITH INTENTION <b>●</b></span><span>PHILIPPINES</span></div>
    </footer>
  </div>
</template>



