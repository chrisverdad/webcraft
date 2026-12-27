<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { motion, AnimatePresence, LayoutGroup } from 'motion-v'
import emblemUrl from '../img/emblem transparent.png'
import logoUrl from '../img/emblem w.png'
import sentryPhase1Url from '../img/sentry/phase 1.jpeg'
import sentryPhase2Url from '../img/sentry/phase 2.jpeg'
import sentryPhase3Url from '../img/sentry/phase 3.jpeg'
import sentryPhase4Url from '../img/sentry/phase 4.jpeg'

const activeView = ref('home')
const selectedProject = ref(null)
const expandedMember = ref(null)
const viewHistory = []
const mobileMenuOpen = ref(false)
const prefersReducedMotion = ref(
  typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches,
)

function currentState() {
  return {
    view: activeView.value,
    project: selectedProject.value,
    member: expandedMember.value,
  }
}

function restoreState(state) {
  activeView.value = state.view
  selectedProject.value = state.project
  expandedMember.value = state.member
  mobileMenuOpen.value = false
  window.scrollTo({ top: 0, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' })
}

function navigateTo(view) {
  const nextState = { view, project: null, member: expandedMember.value }
  if (view !== activeView.value || selectedProject.value !== null) {
    viewHistory.push(currentState())
  }
  activeView.value = nextState.view
  selectedProject.value = nextState.project
  mobileMenuOpen.value = false
  window.history.pushState({ appView: nextState }, '', window.location.pathname)
  window.scrollTo({ top: 0, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' })
}

const team = [
  {
    id: 'member-01',
    name: 'RYAN',
    role: 'Team Leader / Graphics Designer',
    initials: '01',
    bio: 'Leads the team and oversees project direction while creating compelling visual designs, graphics, and creative assets that establish each project’s identity.'
  },
  {
    id: 'member-02',
    name: 'MELVY',
    role: 'Project Management & Documentation / QA',
    initials: '02',
    bio: 'Coordinates project requirements, manages documentation, monitors progress, and performs quality assurance to ensure every deliverable meets the expected standards.'
  },
  {
    id: 'member-03',
    name: 'CYRIL',
    role: 'Developer',
    initials: '03',
    bio: 'Develops and implements website features, builds functional interfaces, and ensures that each solution works smoothly and reliably.'
  },
  {
    id: 'member-04',
    name: 'CHRISTIAN',
    role: 'Developer',
    initials: '04',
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

function openProject(id) {
  viewHistory.push(currentState())
  selectedProject.value = id
  activeView.value = 'project'
  mobileMenuOpen.value = false
  window.history.pushState({ appView: currentState() }, '', window.location.pathname)
  window.scrollTo({ top: 0, behavior: prefersReducedMotion.value ? 'auto' : 'smooth' })
}
function goTo(view) {
  navigateTo(view)
}
function backToProjects() {
  goBack()
}
function goBack() {
  const previous = viewHistory.pop()
  if (previous) {
    restoreState(previous)
    window.history.replaceState({ appView: previous }, '', window.location.pathname)
  } else {
    const homeState = { view: 'home', project: null, member: null }
    restoreState(homeState)
    window.history.replaceState({ appView: homeState }, '', window.location.pathname)
  }
}
function toggleMember(id) {
  if (expandedMember.value === id) {
    expandedMember.value = null
    if (viewHistory.length) {
      const top = viewHistory[viewHistory.length - 1]
      if (top.view === 'team' && top.member === null) viewHistory.pop()
    }
  } else {
    if (expandedMember.value === null) viewHistory.push(currentState())
    expandedMember.value = id
  }
}

function handleBrowserPopState() {
  if (viewHistory.length > 0) {
    const previous = viewHistory.pop()
    restoreState(previous)
  } else {
    const homeState = { view: 'home', project: null, member: null }
    restoreState(homeState)
    window.history.replaceState({ appView: homeState }, '', window.location.pathname)
  }
}

onMounted(() => {
  window.history.replaceState({ appView: currentState() }, '', window.location.pathname)
  window.addEventListener('popstate', handleBrowserPopState)
})

onBeforeUnmount(() => {
  window.removeEventListener('popstate', handleBrowserPopState)
})
</script>

<template>
  <div class="site-shell">
    <div class="ambient ambient-one"></div>
    <div class="ambient ambient-two"></div>

    <header class="topbar">
      <div class="header-inner">
        <a class="brand" href="#" @click.prevent="goTo('home')" aria-label="WebCraft Studio home">
          <img :src="logoUrl" alt="WebCraft Studio" class="brand-logo" />
          <span class="brand-name"><span>WebCraft</span> <span>Studio</span></span>
        </a>
        <nav class="desktop-nav" aria-label="Main navigation">
          <button v-for="item in [{label:'Home',view:'home'},{label:'Services',view:'services'},{label:'Projects',view:'projects'},{label:'Team',view:'team'}]" :key="item.view" :class="{ active: activeView === item.view || (activeView === 'project' && item.view === 'projects') }" @click="goTo(item.view)">{{ item.label }}</button>
        </nav>
        <button class="nav-cta" @click="goTo('contact')">LET'S TALK <span>↗</span></button>
        <button class="mobile-menu-button" type="button" :aria-expanded="mobileMenuOpen" aria-controls="mobile-navigation" aria-label="Toggle navigation" @click="mobileMenuOpen = !mobileMenuOpen">
          <span></span><span></span>
        </button>
      </div>
      <AnimatePresence>
        <motion.nav v-if="mobileMenuOpen" id="mobile-navigation" class="mobile-nav" aria-label="Mobile navigation" :initial="{opacity:0,y:-8}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-8}" :transition="{duration:prefersReducedMotion ? 0 : .2}">
          <button v-for="item in [{label:'Home',view:'home'},{label:'Services',view:'services'},{label:'Projects',view:'projects'},{label:'Team',view:'team'}]" :key="item.view" :class="{ active: activeView === item.view || (activeView === 'project' && item.view === 'projects') }" @click="goTo(item.view)">{{ item.label }}</button>
          <button class="mobile-talk" @click="goTo('contact')">LET'S TALK ↗</button>
        </motion.nav>
      </AnimatePresence>
    </header>

    <main>
      <LayoutGroup>
      <AnimatePresence mode="wait">
        <motion.section v-if="activeView === 'home'" key="home" class="page-view" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
          <section class="hero section-wrap">
            <div class="hero-copy">
              <div class="eyebrow"><span class="pulse-dot"></span> INDEPENDENT DIGITAL STUDIO <span class="eyebrow-line"></span> EST. 2026</div>
              <h1>WE BUILD<br />THE <em>WEB</em><br />DIFFERENT<span class="green-dot">.</span></h1>
              <p class="hero-description">We turn ideas into meaningful digital experiences. From first sketch to final launch, we design, develop, and maintain websites built to move businesses forward.</p>
              <div class="hero-actions">
                <button class="button-primary" @click="goTo('projects')">EXPLORE OUR WORK <span>↗</span></button>
                <button class="button-quiet" @click="goTo('services')">WHAT WE DO <span>↓</span></button>
              </div>
              <div class="hero-note"><span>01—03</span> DESIGN. DEVELOP. MAINTAIN.</div>
            </div>
            <div class="hero-art">
              <div class="art-grid"></div>
              <div class="orbit orbit-large"></div><div class="orbit orbit-small"></div>
              <div class="emblem-wrap"><motion.img :src="emblemUrl" alt="WebCraft Studio emblem" class="emblem-image" :layoutId="'home-emblem'" /></div>
              <div class="art-label label-top">CREATIVE<br />ENGINEERING</div>
              <div class="art-label label-bottom">IDEAS INTO<br /><b>INTERFACES.</b></div>
              <div class="art-index">WC—001 / DIGITAL CRAFT</div>
            </div>
            <div class="hero-bottom"><span>SCROLL TO EXPLORE</span><span class="scroll-line"></span><span>PHILIPPINES / AVAILABLE FOR PROJECTS</span></div>
          </section>

          <section class="intro section-wrap">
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

          <section class="home-services section-wrap">
            <div class="section-heading"><div><div class="section-kicker">[ 02 / WHAT WE DO ]</div><h2>BUILT FROM<br /><em>THE GROUND UP.</em></h2></div><button class="text-link" @click="goTo('services')">ALL SERVICES <span>↗</span></button></div>
            <div class="service-strip">
              <article v-for="service in services" :key="service.number" class="service-mini">
                <span class="mini-number">{{ service.number }} / SERVICE</span><h3>{{ service.title }}</h3><p>{{ service.description }}</p><span class="mini-arrow">↗</span>
              </article>
            </div>
          </section>

          <section class="home-projects section-wrap">
            <div class="section-heading"><div><div class="section-kicker">[ 03 / SELECTED WORK ]</div><h2>MADE TO<br /><em>MAKE AN IMPACT.</em></h2></div><button class="text-link" @click="goTo('projects')">VIEW ALL PROJECTS <span>↗</span></button></div>
            <div class="project-grid">
              <article v-for="project in projects" :key="project.id" class="project-card" :class="{ 'sentry-project-card': project.id === 'project-03' }">
                <div class="project-image-wrap" @click="openProject(project.id)">
                  <motion.img :layoutId="project.id" :src="project.cover" :alt="project.name + ' preview'" class="project-image" />
                  <span class="image-open">↗</span><span class="image-index">{{ project.number }} / 03</span>
                </div>
                <div class="project-meta"><div><span>{{ project.category }}</span><h3>{{ project.name }}</h3></div><span class="project-status">{{ project.status }}</span></div>
                <p class="project-short">{{ project.short }}</p>
                <button class="outline-button" @click="openProject(project.id)">VIEW THE PROJECT <span>↗</span></button>
              </article>
            </div>
          </section>

          <section class="commitment section-wrap">
            <div class="section-kicker">[ 04 / OUR COMMITMENT ]</div>
            <h2>NOT JUST A WEBSITE.<br /><em>A LONG-TERM PARTNER.</em></h2>
            <p>We are committed to reliable, creative, and professional website services that help businesses grow digitally. From initial design and development to continuous maintenance and support, we focus on quality solutions and long-term value.</p>
            <span class="commitment-quote">“LET'S BUILD, IMPROVE, AND MAINTAIN YOUR DIGITAL PRESENCE TOGETHER.”</span>
          </section>
        </motion.section>

        <motion.section v-else-if="activeView === 'services'" key="services" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
          <div class="section-wrap inner-hero"><div class="section-kicker">[ 01 / OUR CAPABILITIES ]</div><h1>WHAT WE<br /><em>BRING TO THE WEB.</em></h1><p>Creative thinking meets technical execution. Explore the services that take your online presence from an idea to an experience.</p></div>
          <div class="section-wrap service-list">
            <article v-for="service in services" :key="service.number" class="service-row">
              <div class="service-row-top"><span>{{ service.number }} / 03</span><span>WEBCRAFT STUDIO</span></div>
              <div class="service-row-main"><h2>{{ service.title }}</h2><div><p>{{ service.description }}</p><ul><li v-for="item in service.items" :key="item">{{ item }}</li></ul></div></div>
            </article>
          </div>
          <section class="section-wrap service-end"><h2>HAVE SOMETHING<br /><em>IN MIND?</em></h2><button class="button-primary" @click="goTo('contact')">START A CONVERSATION ↗</button></section>
        </motion.section>

        <motion.section v-else-if="activeView === 'projects'" key="projects" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
          <div class="section-wrap inner-hero"><div class="section-kicker">[ 02 / THE PORTFOLIO ]</div><h1>SELECTED<br /><em>PROJECTS.</em></h1><p>A preview of what's possible. These three spaces are ready for the real WebCraft Studio projects.</p><div class="placeholder-note"><span class="pulse-dot"></span> PROJECT PREVIEWS ARE TEMPORARY PLACEHOLDERS</div></div>
          <div class="section-wrap project-grid project-grid-page">
            <article v-for="project in projects" :key="project.id" class="project-card" :class="{ 'sentry-project-card': project.id === 'project-03' }">
              <div class="project-image-wrap" @click="openProject(project.id)">
                <motion.img :layoutId="project.id" :src="project.cover" :alt="project.name + ' preview'" class="project-image" />
                <span class="image-open">↗</span><span class="image-index">{{ project.number }} / 03</span>
              </div>
              <div class="project-meta"><div><span>{{ project.category }}</span><h3>{{ project.name }}</h3></div><span class="project-status">{{ project.status }}</span></div>
              <p class="project-short">{{ project.short }}</p>
              <button class="outline-button" @click="openProject(project.id)">VIEW THE PROJECT <span>↗</span></button>
            </article>
          </div>
        </motion.section>

        <motion.section v-else-if="activeView === 'project' && currentProject" :key="currentProject.id" class="page-view inner-page project-detail" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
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

        <motion.section v-else-if="activeView === 'team'" key="team" class="page-view inner-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
          <div class="section-wrap inner-hero"><button v-if="expandedMember" class="back-link team-back" type="button" @click="goBack">← BACK TO TEAM</button><div class="section-kicker">[ 03 / THE PEOPLE ]</div><h1>SMALL TEAM.<br /><em>BIG IDEAS.</em></h1><p>Four perspectives, one shared goal: creating thoughtful digital experiences. Meet the people behind WebCraft Studio.</p></div>
          <div class="section-wrap team-grid">
            <article v-for="member in team" :key="member.id" class="team-card" :class="{ 'is-expanded': expandedMember === member.id }" @click="toggleMember(member.id)">
              <div class="member-visual"><motion.div :layoutId="member.id" class="member-monogram"><span>{{ member.initials }}</span><i>WC / TEAM</i></motion.div><span class="member-expand">{{ expandedMember === member.id ? '−' : '+' }}</span></div>
              <div class="member-info"><span>{{ member.role }}</span><h2>{{ member.name }}</h2><AnimatePresence><motion.p v-if="expandedMember === member.id" :initial="{opacity:0,height:0}" :animate="{opacity:1,height:'auto'}" :exit="{opacity:0,height:0}" class="member-bio">{{ member.bio }}</motion.p></AnimatePresence><div class="member-bottom"><span>WEBCRAFT STUDIO</span><span>↗</span></div></div>
            </article>
          </div>
          <div class="section-wrap team-note">FOUR ROLES. ONE COLLABORATIVE PROCESS. <span>THE NAMES ABOVE ARE EDITABLE PLACEHOLDERS.</span></div>
        </motion.section>

        <motion.section v-else-if="activeView === 'contact'" key="contact" class="page-view inner-page contact-page" :initial="{opacity:0,y:16}" :animate="{opacity:1,y:0}" :exit="{opacity:0,y:-12}" :transition="{duration:.35}">
          <div class="section-wrap contact-content"><div class="section-kicker">[ 04 / LET'S WORK TOGETHER ]</div><h1>HAVE AN IDEA?<br /><em>LET'S BUILD IT.</em></h1><p>Tell us what you're imagining. We'd love to help you design, develop, or maintain your next digital experience.</p><a class="button-primary contact-mail" href="mailto:hello@webcraftstudio.com">GET IN TOUCH <span>↗</span></a><span class="contact-placeholder">REPLACE WITH YOUR OFFICIAL EMAIL / SOCIAL LINKS</span></div>
        </motion.section>
      </AnimatePresence>
      </LayoutGroup>
    </main>

    <footer class="footer">
      <div class="footer-main"><a class="brand footer-brand" href="#" @click.prevent="goTo('home')" aria-label="WebCraft Studio home"><img :src="logoUrl" alt="WebCraft Studio" class="brand-logo" /><span class="brand-name"><span>WebCraft</span> <span>Studio</span></span></a><p>DESIGNING THE NEXT<br />DIGITAL EXPERIENCE.</p><button class="footer-top" @click="goTo('home')">BACK TO TOP ↑</button></div>
      <div class="footer-bottom"><span>© 2026 WEBCRAFT STUDIO. ALL RIGHTS RESERVED.</span><span>MADE WITH INTENTION <b>●</b></span><span>PHILIPPINES</span></div>
    </footer>
  </div>
</template>



