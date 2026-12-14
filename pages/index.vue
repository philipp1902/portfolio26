<template>
  <main
    class="portfolio-desktop"
    :class="{ 'xmas-mode': xmasMode, 'has-open-window': openWindows.length > 0 || !!activeImage }"
    @pointermove="movePointer"
    @keydown.esc.window="closeImage"
  >
    <div v-if="showIntro" class="intro-overlay" aria-label="Philipp Maginot portfolio introduction">
      <div class="intro-copy">
        <span class="eyebrow">PORTFOLIO</span>
        <h1>philipp maginot</h1>
      </div>
    </div>
    <div class="wallpaper-grid" aria-hidden="true"></div>

    <header class="system-bar">
      <button class="system-brand" type="button" aria-label="Open Philipp’s profile" @click="openWindow('about')">
        <span class="brand-mark"><img :src="profileImage" alt="" /></span>
        <span>Philipp Maginot</span>
      </button>
      <span class="system-mode">Interaction Designer @HfG Schwäbisch Gmünd @Mercedes-Benz AG</span>
      <time>{{ formattedTime }}</time>
    </header>

    <section class="desktop-area" aria-label="Portfolio desktop">
      <div class="shortcut-grid" aria-label="Open a portfolio window">
        <button
          v-for="shortcut in shortcuts"
          :key="shortcut.key"
          class="desktop-shortcut"
          :class="`shortcut-${shortcut.key}`"
          type="button"
          @click="shortcut.action ? openWindow(shortcut.action) : openProject(shortcut.project!)"
        >
          <span class="shortcut-icon" :class="{ 'shortcut-image': shortcut.image, 'shortcut-app-icon': shortcut.icon }">
            <img v-if="shortcut.image" :src="shortcut.image" :alt="''" />
            <svg v-else-if="shortcut.key === 'bachelorarbeit' || shortcut.key === 'photos'" class="shortcut-folder-glyph" viewBox="0 0 48 48" aria-hidden="true">
              <path d="M5 13.5A3.5 3.5 0 0 1 8.5 10h10l4 4h17A3.5 3.5 0 0 1 43 17.5v19a3.5 3.5 0 0 1-3.5 3.5h-31A3.5 3.5 0 0 1 5 36.5v-23Z" />
              <path d="M5.5 19h37" />
            </svg>
            <span v-else class="shortcut-glyph" :class="`glyph-${shortcut.key}`">{{ shortcut.glyph }}</span>
          </span>
          <span class="shortcut-label">{{ shortcut.label }}</span>
        </button>
      </div>

    </section>

    <TransitionGroup name="window" tag="section" class="window-layer" aria-label="Open portfolio windows">
      <article
        v-for="(windowKey, index) in openWindows"
        :key="windowKey"
        class="app-window"
        :class="[`window-${windowKey}`, { 'is-dragging': draggingWindow?.key === windowKey, 'is-maximized': maximizedWindows.includes(windowKey) }]"
        :style="windowStyle(windowKey, index)"
        @pointerdown="activateWindow(windowKey)"
      >
        <header
          class="window-titlebar"
          @pointerdown="startWindowDrag($event, windowKey)"
          @pointermove="moveWindow($event)"
          @pointerup="stopWindowDrag"
          @pointercancel="stopWindowDrag"
        >
          <div class="window-controls" aria-label="Window controls" @pointerdown.stop>
            <button type="button" aria-label="Close window" @click="closeWindow(windowKey)"></button>
            <button type="button" :aria-label="maximizedWindows.includes(windowKey) ? 'Restore window' : 'Maximize window'" @click="toggleMaximize(windowKey)"></button>
          </div>
          <span class="window-title">{{ windowTitles[windowKey] }}</span>
          <span class="window-index">PM / 2026</span>
        </header>

        <div v-if="windowKey === 'about'" class="window-content about-content" @scroll.passive="handleScroll">
          <button class="about-photo image-open-button" type="button" aria-label="View profile photo" @click="openImage(profileImage, 'Portrait of Philipp Maginot')">
            <img :src="profileImage" alt="Portrait of Philipp Maginot" />
          </button>
          <div class="about-copy">
            <span class="eyebrow">A LITTLE ABOUT ME</span>
            <h2>Hi, I’m Philipp.</h2>
            <p class="profile-headline">
              Generative AI, code and experimental design open up new ways to create unexpected visual experiences.
            </p>
            <p>
              I bring technology, design and creative development together to make new visual ideas tangible. Creative technology in mobility is another interest, especially new ways of interacting with cars.
            </p>
            <div class="about-meta">
              <span><small>BA STUDIES</small>Interaction Design<br />HfG Schwäbisch Gmünd</span>
              <span><small>WORKING FOR</small>Mercedes-Benz AG</span>
            </div>
            <button class="text-link about-projects-link" type="button" @click="openWindow('resume')">
              Explore my resume <span aria-hidden="true">↗︎</span>
            </button>
          </div>
        </div>

        <div v-else-if="windowKey === 'projects'" class="window-content projects-content">
          <aside class="project-sidebar">
            <span class="eyebrow">SELECTED WORK</span>
            <button
              v-for="(project, projectIndex) in visibleProjects"
              :key="project.slug"
              type="button"
              class="project-nav-item"
              :class="{ selected: selectedProject.slug === project.slug }"
              :style="{ '--stack-index': projectIndex }"
              @click="selectProject(project)"
            >
              <span class="project-nav-dot" :style="{ background: project.color }"></span>
              <span>{{ project.title }}</span>
              <span class="nav-arrow" aria-hidden="true">↗︎</span>
            </button>
            <button
              type="button"
              class="project-nav-item project-folder-nav-item"
              :class="{ selected: selectedProject.slug === comingSoonProject.slug }"
              :style="{ '--stack-index': visibleProjects.length }"
              @click="selectProject(comingSoonProject)"
            >
              <svg viewBox="0 0 48 48" aria-hidden="true">
                <path d="M5 13.5A3.5 3.5 0 0 1 8.5 10h10l4 4h17A3.5 3.5 0 0 1 43 17.5v19a3.5 3.5 0 0 1-3.5 3.5h-31A3.5 3.5 0 0 1 5 36.5v-23Z" />
                <path d="M5.5 19h37" />
              </svg>
              <span>Coming soon</span>
              <span class="nav-arrow" aria-hidden="true">↗︎</span>
            </button>
            <span class="sidebar-footnote">{{ visibleProjects.length }} PROJECTS / 1 FOLDER</span>
          </aside>
          <div :key="selectedProject.slug" ref="projectDetailRef" class="project-detail" @scroll.passive="handleScroll">
            <div class="project-heading">
              <div>
                <span class="eyebrow">{{ selectedProject.category }}</span>
                <h2>{{ selectedProject.title }}</h2>
              </div>
              <button
                class="visit-link"
                type="button"
                @click="selectedProject.slug === comingSoonProject.slug ? selectProject(projects[0]) : scrollProjectToGallery()"
              >
                {{ selectedProject.slug === comingSoonProject.slug ? 'Back to work' : selectedProject.resources?.length ? 'View experiments' : 'Jump to gallery' }}
                <span aria-hidden="true">{{ selectedProject.slug === comingSoonProject.slug ? '↗︎' : '↓︎' }}</span>
              </button>
            </div>
            <template v-if="selectedProject.slug === comingSoonProject.slug">
              <div class="coming-soon-folder">
                <div class="coming-soon-folder-heading">
                  <div>
                    <span class="eyebrow">FOLDER / 2 FILES</span>
                    <h3>Work in progress</h3>
                    <p>Two Mercedes-Benz projects will be shared here when they are ready to be published.</p>
                  </div>
                </div>
                <div class="coming-soon-files">
                  <article
                    v-for="(file, fileIndex) in comingSoonFiles"
                    :key="file.name"
                    class="coming-soon-file"
                    :style="{ '--stack-index': fileIndex }"
                  >
                    <span class="coming-soon-icon" aria-hidden="true">
                      <svg viewBox="0 0 48 48">
                        <path d="M12 5h16l8 8v29H12z" />
                        <path d="M28 5v9h8" />
                        <circle cx="24" cy="29" r="8" />
                        <path d="M24 24v5l3 2" />
                      </svg>
                    </span>
                    <div class="coming-soon-file-copy">
                      <span class="eyebrow">FILE / TXT</span>
                      <h3>{{ file.name }}</h3>
                      <p>{{ file.description }}</p>
                    </div>
                  </article>
                </div>
              </div>
            </template>
            <template v-else-if="selectedProject.resources?.length">
              <p class="project-description">{{ selectedProject.description }}</p>
              <div class="experiment-links">
                <a
                  v-for="(resource, resourceIndex) in selectedProject.resources"
                  :key="resource.url"
                  class="experiment-link"
                  :href="resource.url"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <div>
                    <span class="eyebrow">COURSE EXPERIMENT / {{ String(resourceIndex + 1).padStart(2, '0') }}</span>
                    <h3>{{ resource.title }}</h3>
                    <p class="experiment-link-description">{{ resource.description }}</p>
                  </div>
                  <span class="experiment-link-action">Open flipbook ↗︎</span>
                </a>
              </div>
            </template>
            <template v-else>
              <button
                class="project-preview image-open-button"
                type="button"
                :aria-label="`View ${selectedProject.title} project cover`"
                @click="openImage(selectedProject.cover, `${selectedProject.title} project preview`)"
              >
                <img :src="selectedProject.cover" :alt="`${selectedProject.title} project preview`" decoding="async" />
              </button>
              <p class="project-description">{{ selectedProject.description }}</p>
              <div class="project-meta">
                <span><small>MY ROLE</small>{{ selectedProject.role }}</span>
                <span><small>TEAM</small>{{ selectedProject.team }}</span>
              </div>
              <section
                v-for="(section, sectionIndex) in selectedProject.sections"
                :key="section.title"
                class="case-section"
                v-reveal
              >
                <div class="case-copy">
                  <span class="eyebrow">0{{ sectionIndex + 1 }} / {{ selectedProject.category }}</span>
                  <h3>{{ section.title }}</h3>
                  <p>{{ section.description }}</p>
                </div>
                <div v-if="section.images.length" class="case-image-grid">
                  <figure
                    v-for="image in section.images"
                    :key="image.src"
                    class="case-image-card"
                  >
                    <button
                      class="image-open-button case-image-button"
                      type="button"
                      :aria-label="`View ${image.caption}`"
                      @click="openImage(image.src, image.caption)"
                    >
                      <img :src="image.src" :alt="image.caption" loading="lazy" decoding="async" />
                    </button>
                    <figcaption>{{ image.caption }}</figcaption>
                  </figure>
                </div>
              </section>
              <section class="case-gallery">
                <div class="gallery-heading">
                  <div>
                    <span class="eyebrow">MORE VIEWS</span>
                    <h3>Product gallery</h3>
                  </div>
                  <span>{{ selectedProject.gallery.length }} images</span>
                </div>
                <div class="gallery-grid">
                  <figure v-for="image in selectedProject.gallery" :key="image.src" class="gallery-card" v-reveal>
                    <button
                      class="image-open-button gallery-image-button"
                      type="button"
                      :aria-label="`View ${image.caption}`"
                      @click="openImage(image.src, image.caption)"
                    >
                      <img
                        :src="image.src"
                        :alt="image.caption"
                        loading="lazy"
                        decoding="async"
                      />
                    </button>
                    <figcaption>{{ image.caption }}</figcaption>
                  </figure>
                </div>
              </section>
              <div class="project-foot">
                <span>End of case study</span>
                <button type="button" @click="scrollProjectToTop">Back to top ↑︎</button>
              </div>
            </template>
          </div>
        </div>

        <div v-else-if="windowKey === 'resume'" class="window-content resume-content" @scroll.passive="handleScroll">
          <div class="resume-heading">
            <div>
              <span class="eyebrow">PROFILE &amp; EXPERIENCE</span>
              <h2>Designing with<br />curiosity and care.</h2>
            </div>
            <span class="resume-year">2026<br /><small>PORTFOLIO</small></span>
          </div>
          <p class="resume-summary">
            Interaction Design student focused on user-centered digital products, interfaces
            and prototyping. I enjoy making complex things feel simple and useful.
          </p>
          <div class="resume-columns">
            <section>
              <h3>Education</h3>
              <div class="resume-entry">
                <span class="resume-date">FEB 2026 — JUN 2026</span>
                <strong>Exchange Semester — Visual Communication Design</strong>
                <span>Hongik University, Seoul, South Korea</span>
              </div>
              <div class="resume-entry">
                <span class="resume-date">2023 — PRESENT</span>
                <strong>B.A. Interaction Design</strong>
                <span>HfG Schwäbisch Gmünd</span>
              </div>
              <div class="resume-entry">
                <span class="resume-date">2020 — 2023</span>
                <strong>Media Designer Apprenticeship</strong>
                <span>Johannes-Gutenberg-Schule Stuttgart</span>
              </div>
              <div class="resume-entry">
                <span class="resume-date">2011 — 2019</span>
                <strong>High School Diploma</strong>
                <span>Alfred-Amann-Gymnasium</span>
              </div>
              <h3 class="resume-subheading">Volunteer work</h3>
              <div class="resume-entry">
                <strong>University Sports Team Leadership</strong>
                <p>Organized sporting events, managed tasks, and coordinated the team.</p>
              </div>
              <div class="resume-entry">
                <strong>Event Team Member</strong>
                <p>Planned and hosted events and supported first-year students.</p>
              </div>
            </section>
            <section>
              <h3>Experience</h3>
              <p class="resume-seeking"><span aria-hidden="true"></span>Currently looking for a new position</p>
              <div class="resume-entry resume-entry-detailed">
                <span class="resume-date">OCT 2026 — FEB 2027</span>
                <strong>Bachelor’s Thesis Student · Vehicle Staging, Experience &amp; Innovations</strong>
                <span>Mercedes-Benz AG</span>
                <p>
                  Developing an agentic in-car assistant that recognizes drivers’ emotional states through multimodal signals and responds immersively. The work includes system logic and an individual learning model, implemented in a custom logic tool and vehicle app.
                </p>
              </div>
              <div class="resume-entry resume-entry-detailed">
                <span class="resume-date">SEP 2025 — FEB 2026</span>
                <strong>Intern · Vehicle Staging, Experience &amp; Innovations</strong>
                <span>Mercedes-Benz AG</span>
                <p>
                  Developed a generative AI framework to personalize vehicle interfaces and integrate them into the in-car operating system. Connected APIs and created Python scripts and algorithms, while coordinating the project, documenting and testing the work, fixing bugs, managing versions, and benchmarking competing vehicles.
                </p>
              </div>
              <div class="resume-entry">
                <span class="resume-date">MAY 2022 — OCT 2024</span>
                <strong>UX / UI Designer</strong>
                <span>P&amp;A Development</span>
                <p>
                  Created user flows, wireframes, and user-friendly interfaces. Ensured technical feasibility while balancing client needs with design possibilities.
                </p>
              </div>
              <div class="resume-entry">
                <span class="resume-date">2020 — 2023</span>
                <strong>Media Designer Apprenticeship</strong>
                <span>AEB SE</span>
                <p>
                  Developed applications, software components, an icon set, and corporate identity. Developed and led support platforms and conducted user testing. Designed print and digital media, delivered training, and managed the digital asset management system.
                </p>
              </div>
              <div class="resume-entry">
                <span class="resume-date">2016 — 2018</span>
                <strong>eSports Design Projects</strong>
                <span>Different eSport teams</span>
              </div>
            </section>
          </div>
          <section class="resume-extra">
            <div class="resume-group">
              <h3>Skills</h3>
              <div class="skills-row">
                <span>Prototyping</span><span>Coding</span><span>UX/UI Design</span>
                <span>Generative AI</span><span>Prompt Engineering</span><span>AI Workflow Development</span>
                <span>Research</span><span>Testing</span><span>Wireframing</span>
                <span>Visual Design</span><span>Systems Thinking</span><span>3D</span>
              </div>
            </div>
            <div class="resume-group">
              <h3>Tools</h3>
              <div class="skills-row">
                <span>Figma</span><span>Visual Studio Code</span><span>Adobe Creative Suite</span>
                <span>GitHub</span><span>Flux</span><span>ComfyUI</span><span>Protopie</span><span>MS Office</span>
              </div>
            </div>
            <div class="resume-group">
              <h3>Languages</h3>
              <div class="language-list">
                <span><strong>German</strong> Native</span>
                <span><strong>English</strong> Fluent</span>
                <span><strong>French</strong> Basic</span>
                <span><strong>Korean</strong> Basic</span>
              </div>
            </div>
          </section>
        </div>

        <div v-else-if="windowKey === 'contact'" class="window-content contact-content" @scroll.passive="handleScroll">
          <div class="contact-heading">
            <span class="eyebrow">HAVE A GOOD IDEA?</span>
            <h2>Let’s make<br /><span>it happen.</span></h2>
            <p>For questions, collaborations or just to say hello.</p>
            <a class="contact-email" href="mailto:philipp.maginot@outlook.de">
              philipp.maginot@outlook.de <span aria-hidden="true">↗︎</span>
            </a>
            <a class="linkedin-link" href="https://www.linkedin.com/in/philippmaginot/" target="_blank" rel="noopener noreferrer">
              LinkedIn <span aria-hidden="true">↗︎</span>
            </a>
          </div>
        </div>

        <div v-else-if="windowKey === 'bachelorarbeit'" class="window-content bachelorarbeit-content">
          <span class="coming-soon-icon coming-soon-icon-large" aria-hidden="true">
            <svg viewBox="0 0 48 48">
              <path d="M12 5h16l8 8v29H12z" />
              <path d="M28 5v9h8" />
              <circle cx="24" cy="29" r="8" />
              <path d="M24 24v5l3 2" />
            </svg>
          </span>
          <span class="eyebrow">PROJECT IN PROGRESS</span>
          <h2>A more personal in-car experience.</h2>
          <p>
            My thesis explores an in-car companion that interprets a driver’s emotional state from multiple signals and adapts its response. I’m prototyping the underlying logic and learning model in a custom tool and vehicle app.
          </p>
          <button class="text-link coming-soon-folder-link" type="button" @click="openComingSoonFolder">
            Open coming soon folder <span aria-hidden="true">↗︎</span>
          </button>
        </div>

        <div v-else-if="windowKey === 'mercedes-internship'" class="window-content bachelorarbeit-content mercedes-internship-content">
          <span class="coming-soon-icon coming-soon-icon-large mercedes-internship-logo" aria-hidden="true">
            <img src="/images/dock/mercedes.svg" alt="" />
          </span>
          <span class="eyebrow">MERCEDES-BENZ / INTERNSHIP</span>
          <h2>Interfaces tailored to each driver.</h2>
          <p>
            Developed a generative AI framework to personalize interfaces for integration into the in-car operating system. I connected APIs and developed Python scripts and algorithms, while supporting coordination, documentation, testing, debugging, and version control.
          </p>
          <button class="text-link coming-soon-folder-link" type="button" @click="openComingSoonFolder">
            Open coming soon folder <span aria-hidden="true">↗︎</span>
          </button>
        </div>

        <div v-else-if="windowKey === 'photos'" class="window-content photos-content">
          <div class="photos-folder-heading">
            <div>
              <span class="eyebrow">FOLDER / PHOTOS</span>
              <h2>Travel snapshots</h2>
              <p>I love travelling and discovering new things. A photo dump from 2026.</p>
            </div>
            <span class="photos-count">{{ photoImages.length }} ITEMS</span>
          </div>
          <div v-if="photoImages.length" class="photos-grid">
            <figure v-for="photo in photoImages" :key="photo.src" class="photo-card">
              <button
                class="image-open-button"
                type="button"
                :aria-label="`View photo from ${photo.location}`"
                @click="openImage(photo.src, `${photo.location} — ${photo.name}`)"
              >
                <img :src="photo.thumbnail" :alt="`${photo.location} — ${photo.name}`" loading="lazy" decoding="async" />
              </button>
              <figcaption>
                <span>{{ photo.location }}</span>
                <time :datetime="photo.capturedAt">{{ formatPhotoDate(photo.capturedAt) }}</time>
              </figcaption>
            </figure>
          </div>
          <div v-else class="photos-empty-state">
            <span class="eyebrow">EMPTY FOLDER</span>
            <p>Add vacation photos to <code>assets/photos/</code>. JPG, PNG, WebP, and AVIF images will appear here automatically.</p>
          </div>
        </div>

        <div v-else-if="windowKey === 'legal'" class="window-content legal-content">
          <div class="legal-editor">
            <header class="legal-editor-toolbar">
              <span class="legal-file-icon">TXT</span>
              <span>impressum.txt</span>
              <span class="legal-file-mode">PLAIN TEXT</span>
            </header>
            <pre>{{ legalText }}</pre>
          </div>
        </div>

      </article>
    </TransitionGroup>

    <template v-if="xmasMode">
      <div class="xmas-snowfall" aria-hidden="true">
        <span
          v-for="flake in xmasSnowflakes"
          :key="flake.index"
          class="xmas-snowflake"
          :style="{
            left: `${flake.left}%`,
            '--flake-size': `${flake.size}px`,
            '--fall-duration': `${flake.duration}s`,
            '--fall-delay': `${flake.delay}s`,
            '--flake-drift': `${flake.drift}px`,
            '--flake-opacity': flake.opacity,
          }"
        ></span>
      </div>
      <div class="xmas-ground-snow" aria-hidden="true">
        <svg viewBox="0 0 1200 100" preserveAspectRatio="none">
          <defs>
            <linearGradient id="snowbank-fill" x1="0" x2="0" y1="0" y2="1">
              <stop offset="0" stop-color="#fff" />
              <stop offset="1" stop-color="#eaf2f8" />
            </linearGradient>
            <linearGradient id="snowbank-shadow" x1="0" x2="0" y1="0" y2="1">
              <stop offset="0" stop-color="#c9dbe8" stop-opacity=".7" />
              <stop offset="1" stop-color="#e8f0f6" stop-opacity=".2" />
            </linearGradient>
          </defs>
          <path class="snowbank-shadow" d="M0 42 Q110 19 212 37 T420 34 Q520 15 624 35 T824 32 Q945 12 1042 34 T1200 26 V100 H0Z" />
          <path class="snowbank-fill" d="M0 28 Q100 8 210 24 T410 27 Q508 3 622 24 T832 23 Q935 3 1038 22 T1200 15 V100 H0Z" />
          <path class="snowbank-highlight" d="M0 36 Q105 18 215 32 T425 34 Q520 12 630 31 T830 30 Q935 13 1040 29 T1200 23" />
        </svg>
      </div>
    </template>

    <label
      v-if="xmasToggleVisible"
      class="xmas-toggle"
    >
      <input v-model="xmasMode" class="xmas-toggle-input" type="checkbox" role="switch" aria-label="Winter mode" />
      <span class="xmas-toggle-track" aria-hidden="true"><span></span></span>
      <span>Winter mode</span>
    </label>

    <Transition name="image-window">
      <div v-if="activeImage" class="image-viewer-overlay" @click.self="closeImage">
        <article class="image-viewer-window" role="dialog" aria-modal="true" :aria-label="activeImage.alt">
          <header class="image-viewer-titlebar">
            <button class="window-control-dot" type="button" aria-label="Close image preview" @click="closeImage"></button>
            <h2>{{ activeImage.alt }}</h2>
          </header>
          <div class="image-viewer-content">
            <img :src="activeImage.src" :alt="activeImage.alt" />
          </div>
        </article>
      </div>
    </Transition>

    <footer class="desktop-footer">
      <button class="dock-launcher" type="button" aria-label="Open About" @click="openWindow('about')">
        <span class="dock-icon dock-profile"><img :src="profileImage" alt="" /></span>
        <span class="dock-tooltip">About me</span>
      </button>
      <button class="dock-launcher" type="button" aria-label="Open projects" @click="openWindow('projects')">
        <span class="dock-icon"><img src="/images/dock/projects.svg" alt="" /></span>
        <span class="dock-tooltip">Projects</span>
      </button>
      <button class="dock-launcher" type="button" aria-label="Open Resume" @click="openWindow('resume')">
        <span class="dock-icon"><img src="/images/dock/cv.svg" alt="" /></span>
        <span class="dock-tooltip">Resume</span>
      </button>
      <button class="dock-launcher" type="button" aria-label="Contact Philipp" @click="openWindow('contact')">
        <span class="dock-icon"><img src="/images/dock/mail.svg" alt="" /></span>
        <span class="dock-notification" aria-hidden="true"></span>
        <span class="dock-tooltip">Contact</span>
      </button>
    </footer>

    <div class="legal-credit">
      <span>© 2026 Philipp Maginot. All rights reserved.</span>
      <button type="button" @click="openWindow('legal')">Legal</button>
    </div>

    <span class="cursor-dot" :class="{ 'xmas-cursor': xmasMode }" aria-hidden="true"></span>
  </main>
</template>

<script setup lang="ts">
import { nextTick, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import profileImage from '~/assets/me-square.png'

type WindowKey = 'about' | 'projects' | 'resume' | 'contact' | 'bachelorarbeit' | 'mercedes-internship' | 'photos' | 'legal'

interface ProjectSection {
  title: string
  description: string
  images: ProjectImage[]
}

interface ProjectImage {
  src: string
  caption: string
}

interface ProjectResource {
  title: string
  description: string
  url: string
}

interface PortfolioProject {
  title: string
  slug: string
  category: string
  description: string
  role: string
  team: string
  image: string
  cover: string
  color: string
  sections: ProjectSection[]
  gallery: ProjectImage[]
  icon?: boolean
  resources?: ProjectResource[]
}

const projects: PortfolioProject[] = [
  {
    title: 'MAVI',
    slug: 'mavi',
    category: 'Interface Design',
    description: `Mavi ("Music and Volume Interface") is designed to make music control in older cars easier, safer, and more user-friendly. Its intuitive operation allows use without looking, enhancing both safety and convenience. The design integrates seamlessly into the car's interior, while the Performance version offers a sportier look and customized controls for a unique experience.

Born from a passion for cars and music, Mavi modernizes older vehicles with a simple interface that connects phone and car. Tactile controls reduce distractions, improving road safety and making every drive more enjoyable.`,
    role: 'Concept, Prototyping, Testing, Interface, UX/UI',
    team: 'Marlon Mutlu, Philipp Maginot',
    image: '/images/mavi/mavi-front.png',
    cover: '/images/mavi/mavi-large.png',
    color: '#b7c8e8',
    sections: [
      {
        title: 'Scribbles',
        description: 'Our sketches explored diverse interface layouts and gadget designs, evaluating displays, toggle switches, mounting options, and positioning for optimal usability. We focused on developing a haptic user interface that enhances interaction through touch and tactile feedback. Key considerations included multi-sensory engagement, blind operability, three-dimensional design, and intuitive navigation, ensuring seamless peripheral operation to simplify everyday tasks.',
        images: [{ src: '/images/mavi/mavi-1.png', caption: 'First scribbles' }],
      },
      {
        title: 'First prototype',
        description: 'To test our idea and the gadget, we built a semi-functional prototype out of cardboard. This corresponded to the size dimensions we had planned and had our first control interface.\n\nThe prototype had a slightly too large but functional strap to hold it in place. Unfortunately, the foam had not yet been fitted. The rotating wheel consisted of a toilet paper roll and could be rotated freely. The middle control module was connected to the base and the wristband. It was easy to push and could be tilted in different directions, as was planned for the final prototype. Initially, we wanted to test different interface layouts and could change the layout. In the end, however, we decided against this and went into the test phase with our preferred interface.',
        images: [{ src: '/images/mavi/mavi-2.png', caption: 'Cardboard prototype for initial testing' }],
      },
      {
        title: 'Usability testing',
        description: 'The usability testing aimed to assess whether our product and interface were intuitive and usable. In a distraction-free setting, multiple users tested the gadget, completing tasks like adjusting volume, switching songs, and pressing pause. A final interview addressed usability questions.\n\nResults showed an ideal size, good placement options, and a user-friendly interface. The volume dial and magnetic mount were well received, while the vertical song selection and unclear car connection caused confusion. As a result, the song selection was redesigned horizontally, with the magnetic mount and memory foam ensuring stability.',
        images: [{ src: '/images/mavi/mavi-3.png', caption: 'User testing session with prototype' }],
      },
      {
        title: 'Design prototype',
        description: 'Building on design iterations and user testing, we developed a streamlined model that integrates key learnings from previous versions. The final design features a textured side panel for intuitive finger placement and essential music control functions. Edge illumination enhances the premium feel while enabling easy identification of controls in low-light conditions through haptic elements. Additionally, the icons themselves are haptic, further reinforcing a tactile and intuitive user experience. To ensure seamless usability, the gadget is securely mounted on the steering wheel with a non-slip grip, allowing for effortless one-finger operation without taking eyes off the road. After usability testing and refinements, we finalized the design, selected materials, and created our second iteration—the Performance Model. Both models were rendered in Blender, and we produced a semi-functional prototype for real-world testing.',
        images: [{ src: '/images/mavi/mavi-4.png', caption: 'Final design prototype with refined controls' }],
      },
    ],
    gallery: [
      { src: '/images/mavi/mavi-5.png', caption: 'MAVI mounted on steering wheel' },
      { src: '/images/mavi/mavi-6.png', caption: 'Close-up of control interface' },
      { src: '/images/mavi/mavi-7.png', caption: 'Button detail with haptic elements' },
      { src: '/images/mavi/mavi-8.png', caption: 'Control overview' },
      { src: '/images/mavi/mavi-9.png', caption: 'Back view showing bracket' },
      { src: '/images/mavi/mavi-10.png', caption: 'MAVI on steering wheel' },
    ],
  },
  {
    title: 'KonradAI',
    slug: 'konradai',
    category: 'Application Design',
    description: 'KonradAI guides international applicants through the complex visa application process at German foreign missions, making the procedure easier and more understandable. Scheduling visa appointments is a major challenge for many applicants, as the process is often confusing, time-consuming, and marked by limited availability. We have addressed this issue and developed an extension-based solution that simplifies the booking process.',
    role: 'Research, UX Concept & Prototyping, Visual Design, Design System, Quality Assurance',
    team: 'Marlon Mutlu, Jonas Wienberg, Philipp Maginot',
    image: '/images/konradai/konradai-front.png',
    cover: '/images/konradai/konradai-large.png',
    color: '#d8b27b',
    sections: [
      {
        title: 'Challenges',
        description: 'Applying for a German visa is often frustrating due to poor usability and structural inefficiencies. The platform overwhelms users with unstructured text, making it difficult to find relevant information. There is no filtering, personalization, or mobile optimization. The appointment system is unreliable, offering only a four-week booking window that is often full, with no waiting list or notifications for open slots. Navigation is confusing, with excessive redirects and inconsistent button placement, leading users in circles. To improve this experience, we developed “How might we” questions to explore solutions that support users before, during, and after the process.',
        images: [{ src: '/images/konradai/konradai-1.png', caption: 'Overwhelming page of appointment system' }],
      },
      {
        title: 'Research',
        description: 'In addition to developing value proposition canvas and researching our target group, we analyzed the different visa types and the application process for our South African persona. We examined the various websites that applicants must navigate—often risking getting lost in an endless loop of information.\n\nOne major pain point is that Schengen visas (up to 90 days) are not processed by the German state itself but by an external service provider handling applications for multiple countries. Since our project could not focus on this area, we shifted to national visas. During our research, we encountered numerous internal processes that were neither transparent nor accessible.',
        images: [{ src: '/images/konradai/konradai-2.png', caption: 'Our value proposition canvas' }],
      },
      {
        title: 'User and screen flow',
        description: 'We initially developed a comprehensive user flow to determine where our product could best support the user. In the subsequent ideation phase, we sketched initial ideas, analyzed their pros and cons, and derived the screen flow from that. This begins with registration, followed by the selection of the country and the length of stay. A chat wireframe guides the users through the process up to the appointment booking. During this phase, we also explored different options, such as an integrated central hub or Chrome extensions, ultimately deciding on the extension. Additionally, we considered how we could leverage AI and other technologies to enhance the user experience. The screen flow was essential for designing the final layout and helped us optimize user navigation and interaction in a targeted way.',
        images: [{ src: '/images/konradai/konradai-3.png', caption: 'Screen flow' }],
      },
      {
        title: 'Design system',
        description: 'We decided on a primary color that serves as the central design element throughout the product. We also incorporated various shades of white and gray to represent text and background in different elevations. Additionally, we have thoroughly checked all design elements for accessibility to ensure they are barrier-free and user-friendly. For the font, we chose DM Sans and set the font sizes. We also worked with generous spacing and rounded corners to create a modern, readable aesthetic. All design elements are structured in 8-pixel increments to ensure consistency and harmony. We also designed a logo and customized icons and components from the UI Kit Gridstudio, developing a tailored and functional design.',
        images: [{ src: '/images/konradai/konradai-4.png', caption: 'Design system components and color palette' }],
      },
      {
        title: 'Final product',
        description: 'KonradAI simplifies the visa appointment process by skipping unnecessary pages and directly redirecting users to the correct visa page for booking an appointment. The process begins with a simple registration, where users provide their name and email. By agreeing to the terms and privacy policy, data security is ensured. To find the right visa, the plugin asks for the user’s country of origin, destination, and planned stay, guiding them to the correct option. All entered information is summarized and can be reviewed and adjusted before final confirmation. Additionally, the integrated AI chatbot, Konrad, offers personalized assistance by searching for available appointments, making the booking process more efficient and transparent. Since Chrome extensions do not work on smartphones, an app version of KonradAI is also available, ensuring users can access the service on any device.',
        images: [{ src: '/images/konradai/konradai-5.png', caption: 'Final product interface on appointment system page' }],
      },
    ],
    gallery: [
      { src: '/images/konradai/konradai-6.png', caption: 'KonradAI in Chrome store' },
      { src: '/images/konradai/konradai-7.png', caption: 'Registration screen' },
      { src: '/images/konradai/konradai-8.png', caption: 'Confirmation page' },
      { src: '/images/konradai/konradai-9.png', caption: 'Date picker for departure' },
      { src: '/images/konradai/konradai-10.png', caption: 'Success screen' },
      { src: '/images/konradai/konradai-11.png', caption: 'Mobile application view' },
    ],
  },
  {
    title: 'Community & Help Center',
    slug: 'aeb',
    category: 'Web Interface Design',
    description: 'I developed two independent subpages that complement and extend the main website. The first is a Help Center, providing users with comprehensive information about products, maintenance, and usage. The second is a Community page, where users can ask questions and engage with other customers or company experts. Both pages were designed to enhance the overall user experience by offering valuable resources and fostering interaction within the platform.',
    role: 'Concept, Prototyping, Testing, Interface, UX/UI, Graphic Design',
    team: 'Philipp Maginot',
    image: '/images/aeb-front.png',
    cover: '/images/aeb/aeb-large.png',
    color: '#95b9a7',
    sections: [
      {
        title: 'Challenges',
        description: 'One of the main challenges in this project was developing a clear and intuitive structure for both subpages. Over the course of three months, I collaborated with key stakeholders to define goals and expectations, starting with brainstorming, rough sketches, and wireframing, which were refined through discussions and iterations with colleagues. Frequent feedback loops helped shape the usability and overall structure.\n\nAlthough the project was independent, it was subject to regular reviews to maintain quality. Incorporating the new design system and updated corporate identity (CI) also posed a challenge, as it required balancing brand consistency with fresh visual elements. While designing custom icons was a secondary task, I ensured they complemented the overall visual identity and improved usability.',
        images: [{ src: '/images/aeb/aeb-1.png', caption: 'Scribbles for hero section' }],
      },
      {
        title: 'Testing',
        description: 'To ensure a high-quality user experience, I conducted multiple usability tests with internal users from foreign trade and logistics. Their feedback was instrumental in refining both the design and functionality, ensuring the interface aligned with real workflows. By observing interactions and addressing usability issues, I was able to create a more intuitive and effective solution. Additionally, the insights gained from these tests will inform future iterations of the design system, helping it remain adaptable and aligned with the company’s evolving needs.',
        images: [{ src: '/images/aeb/aeb-2.png', caption: 'Help Center department overview' }],
      },
      {
        title: 'Responsive design',
        description: 'A crucial aspect of this project was ensuring that the design was responsive and adapted seamlessly across different devices. I took into account the varying screen sizes and user contexts, adjusting layouts, navigation, and content to provide a smooth and consistent experience on both desktop and mobile. Given that the target audience frequently accesses the platform on their mobile devices, it was essential to ensure the mobile experience was just as intuitive and functional as on desktop. This approach ensured that the website was not only visually appealing but also user-friendly, regardless of the device used.',
        images: [{ src: '/images/aeb/aeb-3.png', caption: 'Responsive screens' }],
      },
      {
        title: 'Learnings',
        description: 'Throughout this project, I gained valuable lessons that have shaped my approach to UI design and collaboration. Effective communication, both within the team and with stakeholders, ensured everyone was aligned on goals and helped avoid misunderstandings, making the process smoother. I also improved my ability to collaborate with external teams, balancing technical requirements with the design vision to meet user needs and business objectives. Presenting projects confidently became an important skill, allowing me to clearly explain design decisions. Additionally, managing an independent project strengthened my organization, planning, and time-management skills. Lastly, working with the new design system expanded my technical expertise, further enhancing my design process.',
        images: [{ src: '/images/aeb/aeb-4.png', caption: 'Close-up of search bar with suggestions' }],
      },
    ],
    gallery: [
      { src: '/images/aeb/aeb-5.png', caption: 'Detail page of Community post' },
      { src: '/images/aeb/aeb-6.png', caption: 'Overview page with quick links' },
      { src: '/images/aeb/aeb-7.png', caption: 'Detail page of Help Center' },
      { src: '/images/aeb/aeb-8.png', caption: 'Community articles overview' },
    ],
  },
  {
    title: 'Transport Management Software',
    slug: 'tms',
    category: 'Web Interface Design',
    description: 'I contributed to the AEB Transport Management Software by designing an intuitive interface that streamlines planning, execution, and optimization across the supply chain. The software integrates AEB Cloud Services with partner solutions, enabling automated processes from freight procurement to delivery. My design enhances usability, ensuring a seamless experience for managing inbound, outbound, intercompany, and return shipments efficiently.',
    role: 'Concept, Interface, UX/UI',
    team: 'Philipp Maginot',
    image: '/images/tms/tms-front.png',
    cover: '/images/tms/tms-large.png',
    color: '#91b5ca',
    sections: [
      {
        title: 'Challenges',
        description: 'I collaborated closely with the frontend development team while the design system was being developed to align with the company’s new corporate identity. I worked with newly made Figma components and created new ones to ensure consistency across the software. By fully understanding the product and its requirements, I was able to ensure the design seamlessly integrated with the evolving design system and met the software’s overall goals.',
        images: [{ src: '/images/tms/tms-1.png', caption: 'Overview screen ideas' }],
      },
      {
        title: 'Testing',
        description: 'To ensure a high-quality user experience, I conducted multiple usability tests with internal users from foreign trade and logistics. Their feedback was instrumental in refining both the design and functionality, ensuring the interface aligned with real workflows. By observing interactions and addressing usability issues, I was able to create a more intuitive and effective solution. Additionally, the insights gained from these tests will inform future iterations of the design system, helping it remain adaptable and aligned with the company’s evolving needs.',
        images: [{ src: '/images/tms/tms-2.png', caption: 'Invoice screen scribble' }],
      },
      {
        title: 'Responsive design',
        description: 'A crucial aspect of this project was ensuring that the design was responsive and adapted seamlessly across different devices. I took into account the varying screen sizes and user contexts, adjusting layouts, navigation, and content to provide a smooth and consistent experience on both desktop and mobile. Given that the target audience frequently accesses the platform on their mobile devices, it was essential to ensure the mobile experience was just as intuitive and functional as on desktop. This approach ensured that the software was not only visually clear but also user-friendly, regardless of the device used.',
        images: [{ src: '/images/tms/tms-3.png', caption: 'Carrier overview screen' }],
      },
      {
        title: 'Learnings',
        description: 'During this project, I gained valuable insights into UI design, particularly in areas like layout organization, maintaining clarity, and handling complexity in design. I deepened my knowledge of Figma, working extensively with components, styles, and managing their various states. This involved not only designing reusable components but also setting up auto-layouts, ensuring consistency, and streamlining the design process for future updates. I also learned how to organize large design files efficiently, using pages, frames, and nested components to keep everything structured and easy to navigate. Collaborating closely with the frontend development team provided me with hands-on experience in development processes, including using tools like Storybook and understanding tasks like merging. Additionally, I gained a deeper understanding of the product itself, which allowed me to better align the design with its functionality and goals.',
        images: [{ src: '/images/tms/tms-4.png', caption: 'External invoice screen' }],
      },
    ],
    gallery: [
      { src: '/images/tms/tms-5.png', caption: 'Workspace screen' },
      { src: '/images/tms/tms-6.png', caption: 'Carrier selection screen' },
      { src: '/images/tms/tms.png', caption: 'Shipping order screen' },
    ],
  },
  {
    title: 'Seoul Experimentation Dump',
    slug: 'seoul-experimentation-dump',
    category: 'Course Experiments',
    description: 'A collection of small experiments from my courses at Hongik University in Seoul. We were encouraged to explore, test and play with ideas rather than create large, polished projects. I used generative AI to try different tools, workflows and visual directions.',
    role: 'Course experiments',
    team: 'Hongik University',
    image: '/images/dock/dump.svg',
    cover: '',
    color: '#b7b4ab',
    sections: [],
    gallery: [],
    icon: true,
    resources: [
      {
        title: 'Digital Photography — Image Deconstruction',
        description: 'Exploring contemporary photography techniques by deconstructing images and tracing them back to their visual building blocks.',
        url: 'https://heyzine.com/flip-book/55c63dfef8.html#page/2',
      },
      {
        title: 'Augmented Space: Fashion & Object — A Virtual Walking Experience',
        description: 'An experimental exploration of augmented reality, from projection mapping to mobile apps, focused on imaginative possibilities rather than practical outcomes.',
        url: 'https://heyzine.com/flip-book/91db7d06b4.html',
      },
      {
        title: '3D Basic Animation — Beyond the Scan',
        description: 'An introduction to the fundamentals of 3D computer animation.',
        url: 'https://heyzine.com/flip-book/ccfec05ff5.html',
      },
    ],
  },
]

const photoMetadata: Record<string, { capturedAt: string; location: string }> = {
  IMG_0496: { capturedAt: '2026-03-15T16:44:06Z', location: 'Seoul, South Korea' },
  IMG_1442: { capturedAt: '2026-04-23T13:22:33Z', location: 'Taipei, Taiwan' },
  IMG_1513: { capturedAt: '2026-04-25T15:29:37Z', location: 'Taipei, Taiwan' },
  IMG_2025: { capturedAt: '2026-05-21T16:41:07Z', location: 'Hong Kong' },
  IMG_2128: { capturedAt: '2026-05-23T10:07:47Z', location: 'Macau' },
  IMG_2216: { capturedAt: '2026-05-24T14:17:00Z', location: 'Hong Kong' },
  IMG_2323: { capturedAt: '2026-05-27T19:45:16Z', location: 'Shanghai, China' },
  IMG_2387: { capturedAt: '2026-05-28T20:30:45Z', location: 'Shanghai, China' },
  IMG_2768: { capturedAt: '2026-06-24T11:24:29Z', location: 'Jeju, South Korea' },
  IMG_3110: { capturedAt: '2026-07-03T13:54:47Z', location: 'Ha Long Bay, Vietnam' },
  IMG_3172: { capturedAt: '2026-07-05T13:07:11Z', location: 'Da Nang, Vietnam' },
  IMG_3405: { capturedAt: '2026-07-11T17:49:41Z', location: 'Kuala Lumpur, Malaysia' },
  IMG_3608: { capturedAt: '2026-07-18T14:28:19Z', location: 'Penang, Malaysia' },
  IMG_3691: { capturedAt: '2026-07-21T12:35:17Z', location: 'Bangkok, Thailand' },
  IMG_3881: { capturedAt: '2026-08-05T13:56:54Z', location: 'Bangkok, Thailand' },
  IMG_4173: { capturedAt: '2026-08-14T16:40:41Z', location: 'Canggu, Indonesia' },
  IMG_4217: { capturedAt: '2026-08-15T15:29:47Z', location: 'Ubud, Indonesia' },
}

const photoDateFormatter = new Intl.DateTimeFormat('en', {
  day: 'numeric',
  month: 'short',
  year: 'numeric',
  timeZone: 'UTC',
})

const originalPhotoSources = new Map<string, string>(
  Object.entries(import.meta.glob<string>('../assets/photos/*.{avif,gif,jpeg,jpg,png,webp}', {
    eager: true,
    import: 'default',
    query: '?url',
  })).map(([path, src]): [string, string] => [
    (path.split('/').pop() ?? '').replace(/\.[^.]+$/, ''),
    src,
  ]),
)
const thumbnailPhotoSources = new Map<string, string>(
  Object.entries(import.meta.glob<string>('../assets/photos/thumbnails/*.jpg', {
    eager: true,
    import: 'default',
    query: '?url',
  })).map(([path, src]): [string, string] => [
    (path.split('/').pop() ?? '').replace(/\.jpg$/, ''),
    src,
  ]),
)

const photoImages = [...originalPhotoSources.entries()].map(([stem, src]) => {
  const name = stem
    .replace(/\.[^.]+$/, '')
    .replace(/[-_]+/g, ' ')
  const metadata = photoMetadata[stem]
  return {
    src,
    thumbnail: thumbnailPhotoSources.get(stem) ?? src,
    name,
    capturedAt: metadata?.capturedAt ?? '',
    location: metadata?.location ?? 'Location unavailable',
  }
}).sort((first, second) => {
  if (!first.capturedAt) return second.capturedAt ? 1 : first.name.localeCompare(second.name)
  if (!second.capturedAt) return -1
  return first.capturedAt.localeCompare(second.capturedAt)
})

const showIntro = ref(true)

function formatPhotoDate(capturedAt: string) {
  return capturedAt ? photoDateFormatter.format(new Date(capturedAt)) : 'Date unavailable'
}

const visibleProjects = projects.filter((project) => project.slug !== 'seoul-experimentation-dump')

const comingSoonProject: PortfolioProject = {
  title: 'Coming soon',
  slug: 'coming-soon',
  category: 'Folder',
  description: '',
  role: '',
  team: '',
  image: '',
  cover: '',
  color: '#9b9e9c',
  sections: [],
  gallery: [],
}

const comingSoonFiles = [
  {
    name: 'Mercedes-Benz_Bachelor_Thesis.txt',
    description: 'Exploring an in-car assistant that reads emotional cues from multiple signals and adapts its responses through a personalized model and vehicle-app prototype.',
  },
  {
    name: 'Mercedes-Benz_Internship.txt',
    description: 'Prototyped an AI workflow for personalized in-car interfaces, connecting APIs and Python experiments to the vehicle system while coordinating and validating delivery.',
  },
]

const legalText = `# Impressum

## Haftungsausschluss

### 1. Inhalt des Onlineangebotes
Der Autor übernimmt keinerlei Gewähr für die Aktualität, Korrektheit, Vollständigkeit oder Qualität der bereitgestellten Informationen. Haftungsansprüche gegen den Autor, welche sich auf Schäden materieller oder ideeller Art beziehen, die durch die Nutzung oder Nichtnutzung der bereitgestellten Informationen bzw. durch die Nutzung fehlerhafter und unvollständiger Informationen verursacht wurden, sind grundsätzlich ausgeschlossen, sofern seitens des Autors kein nachweislich vorsätzliches oder grob fahrlässiges Verschulden vorliegt. Alle Angebote sind freibleibend und unverbindlich. Der Autor behält es sich ausdrücklich vor, Teile der Seiten oder das gesamte Angebot ohne gesonderte Ankündigung zu verändern, zu ergänzen, zu löschen oder die Veröffentlichung zeitweise oder endgültig einzustellen.

### 2. Verweise und Links
Bei direkten oder indirekten Verweisen auf fremde Webseiten ("Hyperlinks"), die außerhalb des Verantwortungsbereiches des Autors liegen, würde eine Haftungsverpflichtung ausschließlich in dem Fall in Kraft treten, in dem der Autor von den Inhalten Kenntnis hat und es ihm technisch möglich und zumutbar wäre, die Nutzung im Falle rechtswidriger Inhalte zu verhindern. Der Autor erklärt hiermit ausdrücklich, dass zum Zeitpunkt der Linksetzung keine illegalen Inhalte auf den zu verlinkenden Seiten erkennbar waren. Auf die aktuelle und zukünftige Gestaltung, die Inhalte oder die Urheberschaft der verlinkten/verknüpften Seiten hat der Autor keinerlei Einfluss. Deshalb distanziert er sich hiermit ausdrücklich von allen Inhalten aller verlinkten/verknüpften Seiten, die nach der Linksetzung verändert wurden. Diese Feststellung gilt für alle innerhalb des eigenen Internetangebotes gesetzten Links und Verweise sowie für Fremdeinträge in vom Autor eingerichteten Gästebüchern, Diskussionsforen, Linkverzeichnissen, Mailinglisten und in allen anderen Formen von Datenbanken, auf deren Inhalt externe Schreibzugriffe möglich sind. Für illegale, fehlerhafte oder unvollständige Inhalte und insbesondere für Schäden, die aus der Nutzung oder Nichtnutzung solcherart dargebotener Informationen entstehen, haftet allein der Anbieter der Seite, auf welche verwiesen wurde, nicht derjenige, der über Links auf die jeweilige Veröffentlichung lediglich verweist.

### 3. Urheber- und Kennzeichenrecht
Der Autor ist bestrebt, in allen Publikationen die Urheberrechte der verwendeten Bilder, Grafiken, Tondokumente, Videosequenzen und Texte zu beachten, von ihm selbst erstellte Bilder, Grafiken, Tondokumente, Videosequenzen und Texte zu nutzen oder auf lizenzfreie Grafiken, Tondokumente, Videosequenzen und Texte zurückzugreifen. Alle innerhalb des Internetangebotes genannten und ggf. durch Dritte geschützten Marken- und Warenzeichen unterliegen uneingeschränkt den Bestimmungen des jeweils gültigen Kennzeichenrechts und den Besitzrechten der jeweiligen eingetragenen Eigentümer. Allein aufgrund der bloßen Nennung ist nicht der Schluss zu ziehen, dass Markenzeichen nicht durch Rechte Dritter geschützt sind! Das Copyright für veröffentlichte, vom Autor selbst erstellte Objekte bleibt allein beim Autor der Seiten. Eine Vervielfältigung oder Verwendung solcher Grafiken, Tondokumente, Videosequenzen und Texte in anderen elektronischen oder gedruckten Publikationen ist ohne ausdrückliche Zustimmung des Autors nicht gestattet.

### 4. Datenschutz
Sofern innerhalb des Internetangebotes die Möglichkeit zur Eingabe persönlicher oder geschäftlicher Daten (Emailadressen, Namen, Anschriften) besteht, so erfolgt die Preisgabe dieser Daten seitens des Nutzers auf ausdrücklich freiwilliger Basis. Die Inanspruchnahme und Bezahlung aller angebotenen Dienste ist – soweit technisch möglich und zumutbar – auch ohne Angabe solcher Daten bzw. unter Angabe anonymisierter Daten oder eines Pseudonyms gestattet. Die Nutzung der im Rahmen des Impressums oder vergleichbarer Angaben veröffentlichten Kontaktdaten wie Postanschriften, Telefon- und Faxnummern sowie Emailadressen durch Dritte zur Übersendung von nicht ausdrücklich angeforderten Informationen ist nicht gestattet. Rechtliche Schritte gegen die Versender von sogenannten Spam-Mails bei Verstössen gegen dieses Verbot sind ausdrücklich vorbehalten.

### Vercel Web Analytics
Diese Website nutzt Vercel Web Analytics, einen Dienst der Vercel Inc., zur statistischen Auswertung von Seitenaufrufen. Laut Vercel werden dafür keine Cookies verwendet; verarbeitet werden aggregierte Nutzungsdaten wie aufgerufene Seiten, Zeitpunkt, Referrer sowie technische Angaben zu Browser und Gerät. Eine kurzlebige, gehashte Kennung wird laut Vercel nach 24 Stunden verworfen. Weitere Informationen: https://vercel.com/docs/analytics/privacy-policy

### 5. Rechtswirksamkeit dieses Haftungsausschlusses
Dieser Haftungsausschluss ist als Teil des Internetangebotes zu betrachten, von dem aus auf diese Seite verwiesen wurde. Sofern Teile oder einzelne Formulierungen der geltenden Rechtslage nicht, nicht mehr oder nicht vollständig entsprechen sollten, bleiben die übrigen Teile des Dokumentes in ihrem Inhalt und ihrer Gültigkeit davon unberührt.

Philipp Maginot
71063 Sindelfingen
Germany
philipp.maginot@outlook.de`

const shortcuts = [
  { key: 'about', label: 'About me', image: profileImage, action: 'about' as const },
  { key: 'projects', label: 'Projects', image: '/images/dock/projects.svg', icon: true, action: 'projects' as const },
  { key: 'resume', label: 'Resume', image: '/images/dock/cv.svg', icon: true, action: 'resume' as const },
  { key: 'contact', label: 'Contact', image: '/images/dock/mail.svg', icon: true, action: 'contact' as const },
  { key: 'bachelorarbeit', label: 'Bachelorarbeit', image: '/images/dock/degree.svg', icon: true, action: 'bachelorarbeit' as const },
  { key: 'mercedes-internship', label: 'AI-powered vehicle UI', image: '/images/dock/mercedes.svg', icon: true, action: 'mercedes-internship' as const },
  { key: 'photos', label: 'Photos', image: '/images/dock/photo.svg', icon: true, action: 'photos' as const },
  ...visibleProjects.map((project) => ({
    key: project.slug,
    label: project.title,
    image: project.image,
    icon: project.icon,
    project: project.slug,
  })),
]

const windowTitles: Record<WindowKey, string> = {
  about: 'About / Philipp',
  projects: 'Projects / Selected work',
  resume: 'Resume / Experience',
  contact: 'Contact / Say hello',
  bachelorarbeit: 'Bachelor’s thesis / Coming soon',
  'mercedes-internship': 'AI-powered vehicle UI / Coming soon',
  photos: 'Photos / Travel',
  legal: 'Legal / impressum.txt',
}

const xmasSnowflakes = Array.from({ length: 150 }, (_, index) => ({
  index,
  left: (index * 37) % 100,
  size: 2.5 + ((index * 13) % 6),
  duration: 8 + ((index * 13) % 120) / 10,
  delay: -((index * 7) % 180) / 10,
  drift: ((index * 19) % 81) - 40,
  opacity: 0.58 + ((index * 17) % 37) / 100,
}))

const openWindows = ref<WindowKey[]>([])
const selectedProject = ref<PortfolioProject>(visibleProjects[0])
const formattedTime = ref('')
const activeImage = ref<{ src: string; alt: string } | null>(null)
const maximizedWindows = ref<WindowKey[]>([])
const xmasToggleVisible = ref(false)
const xmasMode = ref(false)
const projectDetailRef = ref<HTMLElement[]>([])
const windowPositions = reactive<Partial<Record<WindowKey, { left: number; top: number }>>>({})
const draggingWindow = ref<{ key: WindowKey; offsetX: number; offsetY: number } | null>(null)
const revealObservers = new WeakMap<HTMLElement, IntersectionObserver>()
const scrollStates = new WeakMap<HTMLElement, { scrollTop: number; timeout: ReturnType<typeof setTimeout> }>()

let clockTimer: ReturnType<typeof setInterval> | undefined
let introTimer: ReturnType<typeof setTimeout> | undefined
let xmasVisibilityTimer: ReturnType<typeof setInterval> | undefined
let pointerFrame: number | undefined
let pointerPosition: { element: HTMLElement; x: number; y: number } | undefined

const vReveal = {
  mounted(element: HTMLElement) {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      element.classList.add('is-visible')
      return
    }

    element.classList.add('scroll-reveal')
    const observer = new IntersectionObserver(([entry]) => {
      if (entry?.isIntersecting) {
        element.classList.add('is-visible')
        observer.unobserve(element)
      }
    }, {
      root: element.closest('.project-detail'),
      threshold: 0.12,
    })

    revealObservers.set(element, observer)
    observer.observe(element)
  },
  unmounted(element: HTMLElement) {
    revealObservers.get(element)?.disconnect()
    revealObservers.delete(element)
  },
}

function updateClock() {
  formattedTime.value = new Intl.DateTimeFormat('en-GB', {
    weekday: 'short',
    day: '2-digit',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit',
  }).format(new Date())
}

function updateXmasToggleVisibility() {
  const date = new Date()
  const month = date.getMonth()
  xmasToggleVisible.value = month === 10 || month === 11 || (month === 0 && date.getDate() <= 10)
  if (!xmasToggleVisible.value) xmasMode.value = false
}

function movePointer(event: PointerEvent) {
  if (event.pointerType === 'touch') return

  pointerPosition = {
    element: event.currentTarget as HTMLElement,
    x: event.clientX,
    y: event.clientY,
  }
  if (pointerFrame !== undefined) return

  pointerFrame = requestAnimationFrame(() => {
    pointerFrame = undefined
    if (!pointerPosition) return

    const { element, x, y } = pointerPosition
    element.style.setProperty('--cursor-screen-x', `${x}px`)
    element.style.setProperty('--cursor-screen-y', `${y}px`)
  })
}

function handleScroll(event: Event) {
  const element = event.currentTarget as HTMLElement
  const previous = scrollStates.get(element)
  const currentTop = element.scrollTop
  const delta = Math.abs(currentTop - (previous?.scrollTop ?? currentTop))

  if (previous) clearTimeout(previous.timeout)
  element.style.setProperty('--scroll-squeeze', String(Math.min(delta * 0.00035, 0.025)))
  element.classList.add('is-scrolling')

  const timeout = setTimeout(() => {
    element.classList.remove('is-scrolling')
    element.style.removeProperty('--scroll-squeeze')
    scrollStates.delete(element)
  }, 140)
  scrollStates.set(element, { scrollTop: currentTop, timeout })
}

function openWindow(key: WindowKey) {
  openWindows.value = [...openWindows.value.filter((windowKey) => windowKey !== key), key]
}

function toggleMaximize(key: WindowKey) {
  maximizedWindows.value = maximizedWindows.value.includes(key)
    ? maximizedWindows.value.filter((windowKey) => windowKey !== key)
    : [...maximizedWindows.value, key]
}

function openImage(src: string, alt: string) {
  activeImage.value = { src, alt }
}

function closeImage() {
  activeImage.value = null
}

function openProject(slug: string) {
  const project = visibleProjects.find((item) => item.slug === slug)
  if (project) selectProject(project)
  openWindow('projects')
}

function openComingSoonFolder() {
  selectProject(comingSoonProject)
  openWindow('projects')
}

function selectProject(project: PortfolioProject) {
  selectedProject.value = project
  void nextTick(() => {
    const element = projectDetailRef.value[0]
    if (element) element.scrollTop = 0
  })
}

function scrollProjectToGallery() {
  const element = projectDetailRef.value[0]
  if (element) element.scrollTop = element.scrollHeight
}

function scrollProjectToTop() {
  const element = projectDetailRef.value[0]
  if (element) element.scrollTop = 0
}

function activateWindow(key: WindowKey) {
  openWindow(key)
}

function windowStyle(key: WindowKey, index: number) {
  const position = windowPositions[key]
  return {
    zIndex: 10 + index,
    ...(!maximizedWindows.value.includes(key) && position
      ? { left: `${position.left}px`, top: `${position.top}px` }
      : {}),
  }
}

function startWindowDrag(event: PointerEvent, key: WindowKey) {
  if (window.matchMedia('(max-width: 760px)').matches || event.button !== 0) return

  const titlebar = event.currentTarget as HTMLElement
  const windowElement = titlebar.closest('.app-window')
  const bounds = windowElement?.getBoundingClientRect()
  const layerBounds = windowElement?.parentElement?.getBoundingClientRect()
  if (!bounds || !layerBounds) return

  event.preventDefault()
  draggingWindow.value = {
    key,
    offsetX: event.clientX - bounds.left,
    offsetY: event.clientY - bounds.top,
  }
  windowPositions[key] = {
    left: bounds.left - layerBounds.left,
    top: bounds.top - layerBounds.top,
  }
  titlebar.setPointerCapture(event.pointerId)
}

function moveWindow(event: PointerEvent) {
  const drag = draggingWindow.value
  if (!drag) return

  const windowElement = (event.currentTarget as HTMLElement).closest('.app-window')
  const layerBounds = windowElement?.parentElement?.getBoundingClientRect()
  if (!layerBounds) return

  windowPositions[drag.key] = {
    left: Math.min(Math.max(0, event.clientX - drag.offsetX - layerBounds.left), layerBounds.width - 180),
    top: Math.min(Math.max(0, event.clientY - drag.offsetY - layerBounds.top), layerBounds.height - 60),
  }
}

function stopWindowDrag() {
  draggingWindow.value = null
}

function closeWindow(key: WindowKey) {
  openWindows.value = openWindows.value.filter((windowKey) => windowKey !== key)
}

onMounted(() => {
  updateClock()
  clockTimer = setInterval(updateClock, 30_000)
  updateXmasToggleVisibility()
  xmasVisibilityTimer = setInterval(updateXmasToggleVisibility, 60_000)

  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    showIntro.value = false
  } else {
    introTimer = setTimeout(() => {
      showIntro.value = false
    }, 1400)
  }
})

onBeforeUnmount(() => {
  if (clockTimer) clearInterval(clockTimer)
  if (introTimer) clearTimeout(introTimer)
  if (xmasVisibilityTimer) clearInterval(xmasVisibilityTimer)
  if (pointerFrame !== undefined) cancelAnimationFrame(pointerFrame)
})
</script>

<style>
.portfolio-desktop {
  --ink: #17191c;
  --muted: #757b81;
  --paper: #f5f6f4;
  --ease-ui: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  position: fixed;
  inset: 0;
  z-index: 20;
  overflow: hidden;
  color: var(--ink);
  background: #f7f8f6;
  font-size: calc(1rem + 1pt);
  font-family: 'Host Grotesk', Inter, sans-serif;
  cursor: none !important;
}

.portfolio-desktop,
.portfolio-desktop * {
  cursor: none !important;
}

.intro-overlay {
  position: absolute;
  inset: 0;
  z-index: 110;
  display: grid;
  place-items: center;
  background: #f7f8f6;
  pointer-events: none;
  animation: intro-fade 1400ms var(--ease-ui) both;
}

.intro-copy {
  text-align: center;
  animation: intro-zoom 1400ms cubic-bezier(0.52, 0.02, 0.84, 0.3) both;
}

.intro-copy .eyebrow {
  color: #777d81;
}

.intro-copy h1 {
  margin: 8px 0 0;
  color: #17191c;
  font-size: clamp(36px, 5vw, 58px);
  font-weight: 450;
  letter-spacing: -0.07em;
  line-height: 1;
}

@keyframes intro-zoom {
  0% {
    opacity: 0;
    transform: scale(0.88);
  }
  14% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.05);
  }
  100% {
    opacity: 0;
    transform: scale(8);
  }
}

@keyframes intro-fade {
  0%, 62% { opacity: 1; }
  100% { opacity: 0; }
}

.portfolio-desktop a {
  color: inherit;
  text-decoration: none;
}

.portfolio-desktop button {
  color: inherit;
  font: inherit;
}

.wallpaper-grid {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image:
    linear-gradient(rgba(55, 62, 65, 0.045) 1px, transparent 1px),
    linear-gradient(90deg, rgba(55, 62, 65, 0.045) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(ellipse at center, #000 10%, rgba(0, 0, 0, 0.72) 78%, transparent 120%);
}

.cursor-dot {
  position: fixed;
  z-index: 100;
  top: 0;
  left: 0;
  width: 8px;
  height: 8px;
  background: #17191c;
  border-radius: 50%;
  pointer-events: none;
  transform: translate3d(var(--cursor-screen-x, -20px), var(--cursor-screen-y, -20px), 0) translate(-50%, -50%);
}

.xmas-snowfall {
  position: fixed;
  z-index: 6;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.xmas-snowflake {
  position: absolute;
  top: -12px;
  width: var(--flake-size);
  height: var(--flake-size);
  opacity: var(--flake-opacity);
  border-radius: 50%;
  background: radial-gradient(circle at 34% 30%, #fff 0 25%, #f5fbff 52%, #d7e7f2 100%);
  box-shadow: 0 1px 4px rgba(102, 137, 159, 0.32);
  animation: snowflake-fall var(--fall-duration) linear var(--fall-delay) infinite;
  will-change: transform;
}

.xmas-ground-snow {
  position: fixed;
  z-index: 1;
  right: 0;
  bottom: 0;
  left: 0;
  height: 68px;
  pointer-events: none;
  filter: drop-shadow(0 -3px 10px rgba(255, 255, 255, 0.5));
}

.xmas-ground-snow svg {
  width: 100%;
  height: 100%;
}

.snowbank-shadow {
  fill: url(#snowbank-shadow);
}

.snowbank-fill {
  fill: url(#snowbank-fill);
}

.snowbank-highlight {
  fill: none;
  stroke: rgba(255, 255, 255, 0.96);
  stroke-linecap: round;
  stroke-width: 5;
}

.xmas-toggle {
  position: absolute;
  z-index: 2;
  bottom: 22px;
  left: 22px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 0;
  color: #66716b;
  font-size: 12px !important;
  cursor: pointer !important;
}

.xmas-toggle-input {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  clip-path: inset(50%);
}

.xmas-toggle-track {
  width: 27px;
  height: 15px;
  display: flex;
  align-items: center;
  padding: 2px;
  background: rgba(104, 119, 111, 0.26);
  border: 1px solid rgba(75, 96, 83, 0.25);
  border-radius: 999px;
  transition: background 180ms ease;
}

.xmas-toggle-track > span {
  width: 11px;
  height: 11px;
  background: white;
  border-radius: 50%;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  transition: transform 180ms ease;
}

.xmas-toggle-input:checked + .xmas-toggle-track {
  background: #557860;
}

.xmas-toggle-input:checked + .xmas-toggle-track > span {
  transform: translateX(12px);
}

.xmas-toggle-input:focus-visible + .xmas-toggle-track {
  outline: 2px solid #557860;
  outline-offset: 3px;
}

.xmas-mode .desktop-footer {
  z-index: 8;
}

.xmas-mode.has-open-window .xmas-ground-snow,
.xmas-mode.has-open-window .desktop-footer::before {
  display: none;
}

.xmas-mode .dock-launcher {
  z-index: 2;
}

.xmas-mode .cursor-dot {
  width: 23px;
  height: 23px;
  background: radial-gradient(circle at 30% 27%, #fff 0 8%, #f9fdff 24%, #edf6fb 58%, #cbdde9 100%);
  border: 1px solid rgba(201, 220, 233, 0.96);
  border-radius: 50%;
  box-shadow: 0 2px 7px rgba(65, 98, 120, 0.28), inset 2px 2px 4px rgba(255, 255, 255, 0.92);
}

.xmas-mode .cursor-dot::after {
  position: absolute;
  top: 4px;
  left: 5px;
  width: 5px;
  height: 7px;
  content: '';
  background: rgba(255, 255, 255, 0.92);
  border-radius: 50%;
  transform: rotate(34deg);
}

.xmas-mode .desktop-footer::before {
  position: absolute;
  z-index: 3;
  top: -7px;
  right: -7px;
  left: -7px;
  height: 31px;
  content: '';
  border-radius: 48% 53% 34% 37% / 74% 82% 36% 31%;
  background:
    radial-gradient(ellipse 36px 14px at 8% 12px, rgba(255, 255, 255, 0.94) 34%, transparent 100%),
    radial-gradient(ellipse 54px 17px at 28% 13px, rgba(255, 255, 255, 0.96) 34%, transparent 100%),
    radial-gradient(ellipse 46px 14px at 50% 14px, rgba(255, 255, 255, 0.94) 34%, transparent 100%),
    radial-gradient(ellipse 58px 17px at 73% 13px, rgba(255, 255, 255, 0.96) 34%, transparent 100%),
    radial-gradient(ellipse 38px 14px at 94% 14px, rgba(255, 255, 255, 0.92) 34%, transparent 100%),
    radial-gradient(ellipse 172px 12px at 50% 19px, rgba(210, 226, 239, 0.72) 18%, transparent 100%);
  filter: drop-shadow(0 2px 3px rgba(134, 165, 187, 0.38));
  pointer-events: none;
}

.xmas-mode .window-controls,
.xmas-mode .window-title {
  z-index: 2;
}

.xmas-mode .app-window::after {
  position: absolute;
  z-index: 5;
  right: 0;
  bottom: 0;
  left: 0;
  height: 10px;
  content: '';
  background:
    radial-gradient(32px 9px at 10% 3px, rgba(255, 255, 255, 0.96) 58%, transparent 66%),
    radial-gradient(52px 10px at 39% 2px, rgba(255, 255, 255, 0.92) 58%, transparent 66%),
    radial-gradient(44px 9px at 69% 3px, rgba(255, 255, 255, 0.96) 58%, transparent 66%),
    radial-gradient(58px 10px at 94% 2px, rgba(255, 255, 255, 0.92) 58%, transparent 66%);
  pointer-events: none;
}

.xmas-mode .app-window::before {
  position: absolute;
  z-index: 1;
  top: -5px;
  right: 0;
  left: 0;
  height: 29px;
  content: '';
  background:
    radial-gradient(30px 13px at 5% 5px, #fff 58%, transparent 67%),
    radial-gradient(45px 15px at 24% 4px, #fff 58%, transparent 67%),
    radial-gradient(38px 13px at 44% 5px, #fff 58%, transparent 67%),
    radial-gradient(52px 16px at 66% 3px, #fff 58%, transparent 67%),
    radial-gradient(40px 13px at 87% 5px, #fff 58%, transparent 67%),
    linear-gradient(to bottom, #f8fcff 0 38%, rgba(210, 226, 239, 0.7) 68%, transparent 100%);
  filter: drop-shadow(0 2px 4px rgba(134, 165, 187, 0.48));
  pointer-events: none;
}

.xmas-mode .desktop-shortcut::before {
  position: absolute;
  z-index: 2;
  top: 3px;
  left: 50%;
  width: 88px;
  height: 20px;
  content: '';
  border-radius: 51% 47% 34% 41% / 76% 88% 40% 34%;
  background:
    radial-gradient(ellipse 18px 11px at 8% 9px, rgba(255, 255, 255, 0.96) 38%, transparent 100%),
    radial-gradient(ellipse 25px 14px at 30% 10px, rgba(255, 255, 255, 0.98) 38%, transparent 100%),
    radial-gradient(ellipse 22px 12px at 56% 11px, rgba(255, 255, 255, 0.96) 38%, transparent 100%),
    radial-gradient(ellipse 26px 14px at 80% 10px, rgba(255, 255, 255, 0.98) 38%, transparent 100%),
    radial-gradient(ellipse 18px 11px at 98% 11px, rgba(255, 255, 255, 0.94) 38%, transparent 100%),
    radial-gradient(ellipse 42px 10px at 50% 17px, rgba(210, 226, 239, 0.7) 20%, transparent 100%);
  filter: drop-shadow(0 2px 3px rgba(125, 157, 181, 0.42));
  transform: translateX(-50%);
  pointer-events: none;
}

@keyframes snowflake-fall {
  from { transform: translate3d(0, -4vh, 0); }
  to { transform: translate3d(var(--flake-drift), 108vh, 0); }
}

.system-bar {
  position: absolute;
  z-index: 2;
  top: 0;
  right: 0;
  left: 0;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 28px;
  color: #4b4f51;
  font-size: calc((11px + 2px) + 1pt);
  letter-spacing: 0.025em;
  background: rgba(248, 249, 247, 0.48);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(77, 89, 94, 0.1);
}

.system-brand {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 0;
  color: inherit;
  background: transparent;
  border: 0;
  font-weight: 400;
  text-align: left;
}

.system-mode {
  position: absolute;
  top: 50%;
  left: 50%;
  color: inherit;
  font-size: inherit;
  font-weight: 400;
  letter-spacing: 0.01em;
  transform: translate(-50%, -50%);
  white-space: nowrap;
}

.brand-mark {
  width: 21px;
  height: 21px;
  display: block;
  overflow: hidden;
  background: rgba(248, 249, 246, 0.9);
  border-radius: 7px;
}

.brand-mark img,
.caption-mark img,
.dock-profile img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.desktop-area {
  position: absolute;
  z-index: 2;
  inset: 48px 0 74px;
}

.desktop-caption {
  position: absolute;
  top: 25px;
  left: 28px;
  display: flex;
  align-items: center;
  gap: 9px;
  color: rgba(255, 255, 255, 0.78);
  font-size: calc((10px + 2px) + 1pt);
  letter-spacing: 0.035em;
}

.caption-mark {
  display: block;
  width: 23px;
  height: 23px;
  overflow: hidden;
  background: rgba(247, 249, 246, 0.84);
  border-radius: 7px;
}

.caption-divider {
  color: rgba(255, 255, 255, 0.45);
}

.shortcut-grid {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.desktop-shortcut {
  position: absolute;
  width: 144px;
  min-height: 76px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  padding: 5px 4px;
  color: #323638 !important;
  background: transparent;
  border: 1px solid transparent;
  border-radius: 14px;
  text-align: center;
  text-shadow: 0 1px 5px rgba(255, 255, 255, 0.55);
  transition: background 220ms var(--ease-ui), border-color 220ms var(--ease-ui), transform 220ms var(--ease-out);
  pointer-events: auto;
}

.desktop-shortcut:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(77, 89, 94, 0.1);
  backdrop-filter: blur(8px);
  transform: translateY(-2px);
}

.shortcut-about { left: 1.5%; bottom: 10%; }
.shortcut-projects { left: 15%; bottom: 13%; }
.shortcut-resume { left: 49%; top: 1%; }
.shortcut-mavi { left: 64%; top: 14%; }
.shortcut-konradai { right: 2%; top: 2%; }
.shortcut-aeb { left: 3%; top: 36%; }
.shortcut-tms { right: 1%; bottom: 34%; }
.shortcut-contact { left: 32%; top: 43%; }
.shortcut-bachelorarbeit { left: 43%; bottom: 12%; }
.shortcut-mercedes-internship { right: 9%; bottom: 10%; }
.shortcut-photos { right: 27%; bottom: 14%; }

.shortcut-icon {
  position: relative;
  width: 82px;
  height: 82px;
  display: grid;
  place-items: center;
  overflow: hidden;
  color: #323638;
  background: rgba(250, 251, 249, 0.78);
  border: 1px solid rgba(77, 89, 94, 0.12);
  border-radius: 18px;
  box-shadow: 0 6px 14px rgba(56, 67, 72, 0.12);
  backdrop-filter: blur(8px);
}

.shortcut-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.shortcut-app-icon {
  background: rgba(255, 255, 255, 0.88);
}

.shortcut-app-icon img {
  width: 33px;
  height: 33px;
  object-fit: contain;
}

.shortcut-folder-glyph {
  width: 26px;
  height: 26px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 2;
}

.shortcut-glyph {
  font-size: calc((22px + 2px) + 1pt);
}

.glyph-projects {
  color: #323638;
}

.glyph-resume {
  color: #323638;
}

.shortcut-label {
  max-width: 140px;
  display: block;
  overflow: visible;
  font-size: calc((10px + 2px) + 1pt);
  line-height: 1.25;
  overflow-wrap: anywhere;
  text-align: center;
  white-space: normal;
}

.shortcut-bachelorarbeit .shortcut-label {
  font-size: calc(12px + 2.5pt);
}

.window-layer {
  position: absolute;
  inset: 48px 0 74px;
  z-index: 3;
  pointer-events: none;
}

.app-window {
  position: absolute;
  top: 12%;
  left: 22%;
  display: flex;
  flex-direction: column;
  width: min(80vw, 1344px);
  max-height: min(90vh, 972px, calc(100vh - 160px));
  overflow: hidden;
  background: rgba(255, 255, 253, 0.91);
  border: 1px solid rgba(76, 86, 91, 0.16);
  border-radius: 15px;
  box-shadow: 0 28px 80px rgba(4, 10, 18, 0.32), 0 3px 12px rgba(4, 10, 18, 0.12);
  backdrop-filter: blur(18px) saturate(1.08);
  pointer-events: auto;
}

.window-about {
  top: 3%;
  left: 2%;
  width: min(68.5vw, 1128px);
}

.window-projects {
  top: 4%;
  left: 18.5%;
}

.window-resume {
  top: 4%;
  left: 10%;
  width: min(68.5vw, 1116px);
}

.window-contact {
  top: 3%;
  left: calc(50% - min(29vw, 460px));
  width: min(58vw, 920px);
}

.window-bachelorarbeit,
.window-mercedes-internship {
  top: 18%;
  left: 33%;
  width: min(43vw, 680px);
}

.window-photos {
  top: 10%;
  left: 24%;
  width: min(58vw, 900px);
}

.window-legal {
  top: 5%;
  left: 18%;
  width: min(72vw, 1000px);
}

.app-window.is-maximized {
  top: 12px !important;
  right: 12px !important;
  bottom: 12px;
  left: 12px !important;
  width: auto !important;
  max-height: none;
}

.window-titlebar {
  position: relative;
  min-height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  border-bottom: 1px solid #e8e7e2;
  cursor: grab !important;
  touch-action: none;
  user-select: none;
}

.app-window.is-dragging .window-titlebar {
  cursor: grabbing !important;
}

.window-controls {
  position: absolute;
  left: 15px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.window-controls button {
  width: 12px;
  height: 12px;
  padding: 0;
  background: #25272a;
  border: 0;
  border-radius: 50%;
}

.window-controls button:nth-child(2) {
  background: #9c9d9c;
  border-radius: 2px;
}

.window-title {
  color: #73777b;
  font-size: calc((10px + 2px) + 1pt);
  font-weight: 500;
  letter-spacing: 0.04em;
}

.window-index {
  position: absolute;
  right: 17px;
  color: #a4a6a6;
  font-size: calc((8px + 2px) + 1pt);
  letter-spacing: 0.1em;
}

.window-content {
  min-height: 0;
  overflow: auto;
  transform-origin: center;
  transition: transform 140ms cubic-bezier(0.2, 0.75, 0.28, 1);
}

.project-detail {
  transform-origin: center;
  transition: transform 140ms cubic-bezier(0.2, 0.75, 0.28, 1);
}

.window-content.is-scrolling,
.project-detail.is-scrolling {
  transform: scale3d(0.996, calc(1 - var(--scroll-squeeze, 0)), 1);
}

.about-content {
  display: grid;
  grid-template-columns: 0.85fr 1.15fr;
  gap: clamp(24px, 4vw, 48px);
  padding: clamp(25px, 4vw, 42px);
}

.about-photo {
  position: relative;
  min-height: 385px;
  overflow: hidden;
  background: #d5d4ce;
  border-radius: 10px;
}

.about-photo img {
  width: 100%;
  height: 100%;
  position: absolute;
  inset: 0;
  object-fit: cover;
  transition: transform 420ms var(--ease-out), filter 420ms var(--ease-ui);
}

.about-photo:hover img {
  filter: brightness(0.94);
  transform: scale(1.035);
}

.about-copy {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 7px 0;
}

.about-copy h2,
.project-heading h2,
.resume-heading h2,
.contact-heading h2 {
  margin: 12px 0 16px;
  font-family: 'Host Grotesk', Inter, sans-serif;
  font-size: calc((clamp(32px, 4.5vw, 51px) + 2px) + 1pt);
  font-weight: 450;
  letter-spacing: -0.065em;
  line-height: 0.98;
}

.about-copy p,
.project-description,
.resume-summary,
.contact-heading p {
  color: #676d71;
  font-size: calc((12px + 2px) + 1pt);
  line-height: 1.75;
}

.about-copy .profile-headline {
  margin: -5px 0 10px;
  color: #45494b;
  font-size: calc((13px + 2px) + 1pt);
  font-weight: 500;
  line-height: 1.55;
}

.about-meta {
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  margin: 14px 0 20px;
  padding: 14px 0;
  border-top: 1px solid #e2e1dc;
  border-bottom: 1px solid #e2e1dc;
}

.about-meta span {
  display: flex;
  flex-direction: column;
  gap: 5px;
  font-size: calc((10px + 2px) + 1pt);
  line-height: 1.5;
}

.about-meta small {
  color: #93989a;
  font-size: calc((8px + 2px) + 1pt);
  letter-spacing: 0.12em;
}

.text-link,
.visit-link,
.linkedin-link {
  color: #404446 !important;
  font-size: calc((10px + 2px) + 1pt);
  font-weight: 600;
}

.text-link span,
.visit-link span,
.linkedin-link span {
  margin-left: 7px;
}

.projects-content {
  display: grid;
  grid-template-columns: 205px minmax(0, 1fr);
  height: min(82vh, 900px);
  min-height: 0;
  overflow: hidden;
}

.project-sidebar {
  position: sticky;
  top: 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 29px 13px 15px 19px;
  overflow-y: auto;
  border-right: 1px solid #e7e6e1;
  background: rgba(248, 248, 245, 0.6);
}

.project-sidebar .eyebrow {
  margin: 0 0 14px 8px;
}

.project-nav-item {
  --stack-index: 0;
  width: 100%;
  display: grid;
  grid-template-columns: 8px 1fr auto;
  align-items: center;
  gap: 9px;
  padding: 10px 8px;
  color: #646a6e !important;
  background: transparent;
  border: 0;
  border-radius: 6px;
  text-align: left;
  font-size: calc((10px + 2px) + 1pt) !important;
  animation: stack-in 420ms var(--ease-out) both;
  animation-delay: calc(var(--stack-index) * 42ms);
  transition: background 180ms var(--ease-ui), color 180ms var(--ease-ui);
}

.project-nav-item:hover,
.project-nav-item.selected {
  color: #25292c !important;
  background: #eaeae6;
}

.project-folder-nav-item {
  grid-template-columns: 16px 1fr auto;
}

.project-folder-nav-item svg {
  width: 8px;
  height: 8px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 2;
}

.project-nav-dot {
  width: 4px;
  height: 4px;
  border-radius: 3px;
}

.nav-arrow {
  color: #9fa4a5;
  opacity: 0;
  transition: opacity 140ms ease;
}

.project-nav-item:hover .nav-arrow,
.project-nav-item.selected .nav-arrow {
  opacity: 1;
}

.sidebar-footnote {
  margin: auto 0 0 8px;
  padding-top: 16px;
  color: #a1a5a5;
  font-size: calc((7px + 2px) + 1pt);
  letter-spacing: 0.12em;
}

.project-detail {
  min-width: 0;
  min-height: 0;
  height: 100%;
  padding: 28px clamp(20px, 3.2vw, 38px) 18px;
  overflow-y: auto;
  overscroll-behavior: contain;
  scroll-behavior: smooth;
  scrollbar-color: #c9ccca transparent;
  scrollbar-width: thin;
}

.project-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 15px;
  margin-bottom: 20px;
}

.project-heading h2 {
  margin: 7px 0 0;
  font-size: calc((40px + 2px) + 1pt);
}

.visit-link {
  flex-shrink: 0;
  margin-bottom: 5px;
  padding: 8px 13px;
  color: #3c4143 !important;
  background: transparent;
  border: 1px solid #73787a;
  border-radius: 99px;
  transition: color 200ms var(--ease-ui), background 200ms var(--ease-ui), border-color 200ms var(--ease-ui), transform 200ms var(--ease-out);
}

.visit-link:hover {
  color: #fff !important;
  background: #17191c;
  border-color: #17191c;
  transform: translateY(-2px);
}

.project-description {
  max-width: 540px;
  margin: 12px 0 17px;
}

.experiment-links {
  min-width: 0;
  display: grid;
  margin-top: 22px;
  border-top: 1px solid #e5e5e0;
}

.experiment-link {
  min-width: 0;
  min-height: 88px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 18px 2px;
  border-bottom: 1px solid #e5e5e0;
  transition: padding 200ms var(--ease-ui), background 200ms var(--ease-ui);
}

.experiment-link > div {
  min-width: 0;
}

.experiment-link:hover {
  padding-right: 10px;
  padding-left: 10px;
  background: #f7f7f4;
}

.experiment-link h3 {
  margin: 5px 0 0;
  color: #303638;
  font-size: calc(20px + 1pt);
  font-weight: 500;
}

.experiment-link-description {
  max-width: 560px;
  margin: 6px 0 0;
  color: #777d7e;
}

.experiment-link-action {
  flex: 0 0 auto;
  color: #555b5d;
  font-size: calc(11px + 1pt);
}

.project-preview {
  position: relative;
  width: 100%;
  height: clamp(228px, 37vh, 360px);
  display: block;
  padding: 0;
  overflow: hidden;
  background: #e7e4dc;
  border: 0;
  border-radius: 8px;
  text-align: left;
}

.coming-soon-folder {
  padding-top: 8px;
}

.coming-soon-folder-heading {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 18px 0 24px;
  border-bottom: 1px solid #e5e5e0;
}

.coming-soon-folder-heading h3 {
  margin: 5px 0;
  color: #282c2e;
  font-size: calc(24px + 1pt);
  font-weight: 500;
  letter-spacing: -0.035em;
}

.coming-soon-folder-heading p,
.coming-soon-file-copy p {
  max-width: 540px;
  margin: 0;
  color: #6d7274;
  font-size: calc(13px + 1pt);
  line-height: 1.65;
}

.coming-soon-files {
  display: grid;
  gap: 0;
  padding-top: 7px;
}

.coming-soon-file {
  --stack-index: 0;
  display: grid;
  grid-template-columns: 26px minmax(0, 1fr);
  align-items: start;
  gap: 13px;
  padding: 18px 0;
  border-bottom: 1px solid #e5e5e0;
  animation: stack-in 460ms var(--ease-out) both;
  animation-delay: calc(var(--stack-index) * 70ms);
}

.coming-soon-icon {
  width: 26px;
  height: 26px;
  flex: 0 0 auto;
  display: grid;
  place-items: center;
  color: #313638;
  background: #f0f1ee;
  border: 1px solid #e2e3df;
  border-radius: 7px;
}

.coming-soon-icon svg {
  width: 16px;
  height: 16px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 2.5;
}

.coming-soon-file-copy .eyebrow {
  display: block;
  margin: 1px 0 5px;
}

.coming-soon-file-copy h3 {
  margin: 0 0 6px;
  color: #313638;
  font-size: calc(16px + 1pt);
  font-weight: 550;
  letter-spacing: -0.02em;
  overflow-wrap: anywhere;
}

.project-preview img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 350ms ease;
}

.project-preview:hover img {
  transform: scale(1.025);
}

.project-meta {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  gap: clamp(20px, 4vw, 48px);
  margin: 19px 0;
  padding: 15px 0;
  border-top: 1px solid #e5e5e0;
  border-bottom: 1px solid #e5e5e0;
}

.project-meta span {
  display: flex;
  flex-direction: column;
  gap: 5px;
  color: #50575a;
  font-size: calc((11px + 2px) + 1pt);
  line-height: 1.5;
}

.project-meta small {
  color: #999e9e;
  font-size: calc((8px + 2px) + 1pt);
  letter-spacing: 0.13em;
}

.case-section {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  grid-template-areas:
    "eyebrow ."
    "title ."
    "copy images";
  align-items: start;
  column-gap: clamp(20px, 4vw, 48px);
  padding: clamp(28px, 4vw, 48px) 0;
  border-bottom: 1px solid #e5e5e0;
}

.case-copy {
  display: contents;
}

.case-copy > .eyebrow {
  grid-area: eyebrow;
}

.case-copy > h3 {
  grid-area: title;
}

.case-copy > p {
  grid-area: copy;
}

.case-copy h3,
.gallery-heading h3 {
  margin: 9px 0 12px;
  font-family: 'Host Grotesk', Inter, sans-serif;
  font-size: calc((28px + 2px) + 1pt);
  font-weight: 450;
  letter-spacing: -0.045em;
}

.case-copy p {
  margin: 0;
  color: #666d70;
  font-size: calc((12px + 2px) + 1pt);
  line-height: 1.8;
  white-space: pre-line;
}

.case-image-grid {
  display: grid;
  grid-area: images;
  align-self: start;
  gap: 12px;
}

.case-image-card {
  min-width: 0;
  margin: 0;
}

.image-open-button {
  display: block;
  padding: 0;
  overflow: hidden;
  background: transparent;
  border: 0;
  text-align: left;
}

.case-image-grid .image-open-button,
.gallery-card .image-open-button {
  width: 100%;
}

.case-image-grid img,
.gallery-card img {
  width: 100%;
  display: block;
  background: #ededea;
  border-radius: 8px;
  transition: transform 420ms cubic-bezier(0.2, 0.75, 0.28, 1), box-shadow 420ms ease;
}

.case-image-grid .image-open-button:hover img,
.gallery-card .image-open-button:hover img {
  transform: scale(1.015);
  box-shadow: 0 14px 32px rgba(30, 38, 42, 0.12);
}

.case-gallery {
  padding: clamp(30px, 4vw, 50px) 0 25px;
  scroll-margin-top: 20px;
}

.gallery-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: 18px;
}

.gallery-heading h3 {
  margin-bottom: 0;
}

.gallery-heading > span {
  color: #929898;
  font-size: calc((10px + 2px) + 1pt);
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}

.gallery-card {
  min-width: 0;
  margin: 0;
  overflow: hidden;
  border-radius: 8px;
}

.gallery-card img {
  height: auto;
  aspect-ratio: 1.35;
  object-fit: cover;
}

.case-image-card figcaption,
.gallery-card figcaption {
  padding: 8px 2px 3px;
  color: #8a9091;
  font-size: calc((9px + 2px) + 1pt);
  line-height: 1.5;
}

.project-foot {
  display: flex;
  justify-content: space-between;
  padding: 17px 0 10px;
  color: #979b9d;
  font-size: calc((9px + 2px) + 1pt);
  border-top: 1px solid #e5e5e0;
}

.project-foot button {
  padding: 0;
  color: #555b5d !important;
  background: none;
  border: 0;
  font-size: inherit !important;
}

.scroll-reveal {
  opacity: 0;
  transform: translateY(18px);
  transition: opacity 520ms var(--ease-ui), transform 520ms var(--ease-out);
}

.scroll-reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.resume-content {
  padding: clamp(25px, 4vw, 42px);
}

.resume-entry-detailed {
  padding-bottom: 12px;
  border-bottom: 1px solid #e8e8e3;
}

.resume-seeking {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  margin: -5px 0 15px;
  color: #515759;
  font-size: calc(11px + 1pt);
}

.resume-seeking span {
  width: 6px;
  height: 6px;
  flex: 0 0 auto;
  background: #515759;
  border-radius: 50%;
}

.resume-entry {
  animation: stack-in 460ms var(--ease-out) both;
}

.resume-columns section .resume-entry:nth-of-type(2) { animation-delay: 45ms; }
.resume-columns section .resume-entry:nth-of-type(3) { animation-delay: 90ms; }
.resume-columns section .resume-entry:nth-of-type(4) { animation-delay: 135ms; }
.resume-columns section .resume-entry:nth-of-type(5) { animation-delay: 180ms; }
.resume-columns section .resume-entry:nth-of-type(6) { animation-delay: 225ms; }

.resume-entry p {
  margin: 4px 0 0;
  color: #707679;
  font-size: calc((10px + 2px) + 1pt);
  line-height: 1.65;
}

.resume-extra {
  display: grid;
  gap: 20px;
  margin-top: 24px;
  padding-top: 20px;
  border-top: 1px solid #e2e1dc;
}

.resume-group h3 {
  margin: 0;
  color: #888d8e;
  font-size: calc((9px + 2px) + 1pt);
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.language-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 9px 20px;
  margin-top: 10px;
  color: #73797b;
  font-size: calc((10px + 2px) + 1pt);
}

.language-list strong {
  margin-right: 5px;
  color: #343a3d;
  font-weight: 600;
}

.resume-heading {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.resume-heading h2 {
  margin-top: 10px;
  font-size: calc((clamp(36px, 5vw, 56px) + 2px) + 1pt);
}

.resume-year {
  padding-top: 5px;
  font-size: calc((13px + 2px) + 1pt);
  text-align: right;
}

.resume-year small {
  color: #8e9394;
  font-size: calc((8px + 2px) + 1pt);
  letter-spacing: 0.12em;
}

.resume-summary {
  max-width: 570px;
  margin: 0 0 25px;
}

.resume-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  padding-top: 20px;
  border-top: 1px solid #e2e1dc;
}

.resume-columns h3 {
  margin: 0 0 13px;
  color: #888d8e;
  font-size: calc((9px + 2px) + 1pt);
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.resume-columns .resume-subheading {
  margin-top: 36px;
}

.resume-entry {
  display: flex;
  flex-direction: column;
  gap: 3px;
  margin-bottom: 13px;
  font-size: calc((10px + 2px) + 1pt);
}

.resume-entry strong {
  font-size: calc((11px + 2px) + 1pt);
  font-weight: 600;
}

.resume-entry > span:last-child {
  color: #7d8385;
}

.resume-date {
  color: #a0a4a4;
  font-size: calc((7px + 2px) + 1pt);
  letter-spacing: 0.11em;
}

.skills-row {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: 7px;
}

.skills-row span {
  padding: 6px 9px;
  color: #696f72;
  background: #ededea;
  border-radius: 99px;
  font-size: calc((8px + 2px) + 1pt);
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr;
  gap: clamp(25px, 5vw, 60px);
  padding: clamp(28px, 4vw, 45px);
}

.legal-content {
  background: #fff;
}

.legal-editor {
  min-height: 100%;
  background: #fff;
}

.legal-editor-toolbar {
  position: sticky;
  z-index: 1;
  top: 0;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  color: #565d60;
  background: rgba(248, 249, 247, 0.94);
  border-bottom: 1px solid #e8e9e6;
  backdrop-filter: blur(12px);
  font-size: calc(12px + 1pt);
}

.legal-file-icon {
  display: inline-grid;
  place-items: center;
  width: 28px;
  height: 24px;
  color: #454b4d;
  background: #eceeeb;
  border: 1px solid #dfe2df;
  border-radius: 4px;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.legal-file-mode {
  margin-left: auto;
  color: #9a9fa0;
  font-size: calc(9px + 1pt);
  letter-spacing: 0.1em;
}

.legal-editor pre {
  margin: 0;
  padding: 24px 32px 36px;
  color: #33393b;
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', monospace;
  font-size: calc(12px + 1pt);
  line-height: 1.75;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.contact-heading h2 {
  margin: 17px 0 16px;
  font-size: calc((clamp(44px, 6vw, 72px) + 2px) + 1pt);
}

.contact-heading h2 span {
  color: #555b5e;
}

.contact-heading p {
  margin: 0 0 22px;
}

.contact-email {
  display: block;
  padding: 13px 0;
  border-top: 1px solid #e4e3de;
  border-bottom: 1px solid #e4e3de;
  font-size: calc((11px + 2px) + 1pt);
}

.contact-email span {
  float: right;
  color: #555b5e;
}

.linkedin-link {
  display: inline-block;
  margin-top: 17px;
}

.bachelorarbeit-content {
  min-height: 320px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 42px clamp(24px, 6vw, 72px);
  text-align: center;
}

.coming-soon-icon-large {
  width: 36px;
  height: 36px;
  margin-bottom: 23px;
  border-radius: 9px;
}

.coming-soon-icon-large svg {
  width: 22px;
  height: 22px;
}

.bachelorarbeit-content h2 {
  margin: 10px 0 12px;
  color: #272b2d;
  font-size: calc(clamp(28px, 4vw, 40px) + 1pt);
  font-weight: 500;
  letter-spacing: -0.055em;
}

.bachelorarbeit-content p {
  max-width: 470px;
  margin: 0;
  color: #6d7274;
  font-size: calc(14px + 1pt);
  line-height: 1.7;
}

.mercedes-internship-logo img {
  width: 26px;
  height: 26px;
  object-fit: contain;
}

.coming-soon-folder-link {
  margin-top: 20px;
}

.photos-content {
  padding: clamp(24px, 3.2vw, 38px);
}

.photos-folder-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e5e5e0;
}

.photos-folder-heading h2 {
  margin: 7px 0 5px;
  color: #292e30;
  font-size: calc(32px + 1pt);
  font-weight: 500;
  letter-spacing: -0.05em;
}

.photos-folder-heading p,
.photos-empty-state p {
  margin: 0;
  color: #6d7274;
  font-size: calc(13px + 1pt);
  line-height: 1.65;
}

.photos-count {
  flex: 0 0 auto;
  padding-bottom: 4px;
  color: #929898;
  font-size: calc(9px + 1pt);
  letter-spacing: 0.12em;
}

.photos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 16px;
  padding-top: 20px;
}

.photo-card {
  min-width: 0;
  margin: 0;
  animation: stack-in 460ms var(--ease-out) both;
}

.photo-card .image-open-button {
  width: 100%;
  aspect-ratio: 4 / 3;
  border-radius: 8px;
}

.photo-card img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  background: #ededea;
  border-radius: inherit;
  transition: transform 350ms var(--ease-out);
}

.photo-card .image-open-button:hover img {
  transform: scale(1.035);
}

.photo-card figcaption {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
  padding-top: 8px;
  color: #696f72;
  font-size: calc(11px + 1pt);
  overflow-wrap: anywhere;
}

.photo-card time {
  flex: 0 0 auto;
  color: #9a9fa0;
  font-size: calc(9px + 1pt);
}

.photos-empty-state {
  margin-top: 20px;
  padding: 28px;
  background: rgba(245, 246, 244, 0.72);
  border: 1px dashed #d8dbd8;
  border-radius: 10px;
}

.photos-empty-state .eyebrow {
  display: block;
  margin-bottom: 9px;
}

.photos-empty-state code {
  color: #454b4d;
  font-family: 'SFMono-Regular', Consolas, monospace;
  font-size: 0.92em;
}

.desktop-footer {
  position: absolute;
  z-index: 5;
  bottom: 17px;
  left: 50%;
  display: flex;
  align-items: flex-end;
  gap: 8px;
  padding: 8px 10px;
  background: rgba(250, 251, 249, 0.72);
  border: 1px solid rgba(77, 89, 94, 0.12);
  border-radius: 20px;
  box-shadow: 0 14px 40px rgba(56, 67, 72, 0.14);
  backdrop-filter: blur(14px) saturate(1.08);
  transform: translateX(-50%);
}

.dock-launcher {
  position: relative;
  padding: 0;
  background: transparent;
  border: 0;
  transition: transform 220ms var(--ease-out);
}

.dock-launcher:hover {
  transform: translateY(-4px) scale(1.04);
}

.dock-icon {
  position: relative;
  width: 64px;
  height: 64px;
  display: grid;
  place-items: center;
  color: #42484a;
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid rgba(77, 89, 94, 0.12);
  border-radius: 16px;
  box-shadow: 0 3px 7px rgba(0, 0, 0, 0.12);
  font-size: calc((25px + 2px) + 1pt);
}

.dock-icon img {
  width: 24px;
  height: 24px;
  display: block;
  object-fit: contain;
}

.dock-icon.dock-profile {
  overflow: hidden;
  background: #17191c;
  border: 0;
  border-radius: 14px;
  box-shadow: none;
}

.dock-icon.dock-profile img {
  width: 100%;
  height: 100%;
  background: #17191c;
  object-fit: cover;
  object-position: center;
  transform: scale(1.25);
}

.dock-notification {
  position: absolute;
  top: -3px;
  right: -3px;
  width: 6px;
  height: 6px;
  background: #da7765;
  border: 1px solid #f1f3f1;
  border-radius: 50%;
}

.legal-credit {
  position: absolute;
  z-index: 5;
  right: 22px;
  bottom: 24px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: #777d7f;
  font-size: calc(11px + 1pt);
  letter-spacing: 0.01em;
}

.legal-credit a,
.legal-credit button {
  color: #424749;
  text-decoration: underline;
  text-underline-offset: 3px;
  transition: opacity 180ms var(--ease-ui);
}

.legal-credit button {
  padding: 0;
  background: transparent;
  border: 0;
  font: inherit;
}

.legal-credit a:hover,
.legal-credit button:hover {
  opacity: 0.65;
}

.dock-tooltip {
  position: absolute;
  bottom: calc(100% + 11px);
  left: 50%;
  padding: 6px 9px;
  color: #414648;
  background: rgba(255, 255, 255, 0.94);
  border: 1px solid rgba(77, 89, 94, 0.12);
  border-radius: 7px;
  box-shadow: 0 5px 16px rgba(38, 48, 54, 0.1);
  font-size: calc(11px + 1pt);
  line-height: 1;
  opacity: 0;
  pointer-events: none;
  transform: translate(-50%, 5px);
  transition: opacity 180ms var(--ease-ui), transform 180ms var(--ease-out);
  white-space: nowrap;
}

.dock-launcher:hover .dock-tooltip,
.dock-launcher:focus-visible .dock-tooltip {
  opacity: 1;
  transform: translate(-50%, 0);
}

.window-enter-active,
.window-leave-active {
  transition: opacity 330ms var(--ease-ui), transform 330ms var(--ease-out);
}

.window-move {
  transition: transform 280ms var(--ease-out);
}

.window-enter-from,
.window-leave-to {
  opacity: 0;
  transform: translateY(14px) scale(0.985);
}

.window-leave-active {
  pointer-events: none;
}

.window-controls button:hover {
  filter: brightness(1.35);
  transform: scale(1.12);
}

.system-brand:hover,
.text-link:hover,
.linkedin-link:hover,
.contact-email:hover {
  opacity: 0.72;
}

.send-button:hover {
  transform: translateY(-2px);
  background: #17191c;
}

.image-viewer-overlay {
  position: fixed;
  inset: 0;
  z-index: 15;
  display: grid;
  place-items: center;
  padding: 32px;
  background: rgba(38, 45, 49, 0.24);
  backdrop-filter: blur(12px);
}

.image-viewer-window {
  width: min(76vw, 1040px);
  max-height: 82vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: rgba(250, 251, 249, 0.94);
  border: 1px solid rgba(76, 86, 91, 0.16);
  border-radius: 15px;
  box-shadow: 0 28px 80px rgba(28, 38, 43, 0.24);
  backdrop-filter: blur(16px);
}

.image-viewer-titlebar {
  min-height: 50px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 16px;
  border-bottom: 1px solid rgba(76, 86, 91, 0.12);
}

.image-viewer-titlebar .window-control-dot {
  width: 14px;
  height: 14px;
  flex: 0 0 auto;
  padding: 0;
  background: #e26059;
  border: 0;
  border-radius: 50%;
  transition: background-color 160ms ease, transform 160ms ease;
}

.image-viewer-titlebar .window-control-dot:hover {
  background: #cc4f49;
  transform: scale(1.1);
}

.image-viewer-titlebar .window-control-dot:focus-visible {
  outline: 2px solid #a93d38;
  outline-offset: 3px;
}

.image-viewer-titlebar h2 {
  min-width: 0;
  flex: 1;
  overflow: hidden;
  color: #777e81;
  font-size: calc((10px + 2px) + 1pt);
  font-weight: 500;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.image-viewer-titlebar button {
  width: 28px;
  height: 28px;
  padding: 0;
  color: #586268;
  background: rgba(78, 89, 95, 0.08);
  border: 0;
  border-radius: 50%;
  font-size: calc(20px + 1pt);
  line-height: 1;
}

.image-viewer-content {
  min-height: 0;
  display: grid;
  place-items: center;
  padding: 16px;
}

.image-viewer-content img {
  max-width: 100%;
  max-height: calc(82vh - 84px);
  display: block;
  object-fit: contain;
  border-radius: 6px;
}

.image-window-enter-active,
.image-window-leave-active {
  transition: opacity 290ms var(--ease-ui), transform 290ms var(--ease-out);
}

.image-window-enter-from,
.image-window-leave-to {
  opacity: 0;
  transform: scale(0.97);
}

@keyframes stack-in {
  from {
    opacity: 0;
    transform: translateY(10px) scale(0.99);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

body:has(.portfolio-desktop) .custom-cursor {
  display: none !important;
}

@media (max-width: 760px) {
  .system-bar {
    height: 43px;
    padding: 0 15px;
  }

  @media (pointer: coarse) {
    .cursor-dot {
      display: none;
    }
  }

  .system-mode {
    display: none;
  }

  .xmas-toggle {
    top: calc(49px + env(safe-area-inset-top));
    bottom: auto;
    left: 50%;
    transform: translateX(-50%);
  }

  .xmas-mode .desktop-shortcut::before {
    width: 60px;
    height: 16px;
  }

  .desktop-area {
    inset: 43px 0 110px;
  }

  .window-layer {
    inset: 43px 0 69px;
  }

  .shortcut-grid {
    inset: 0 6px 6px;
    display: block;
    overflow: visible;
  }

  .desktop-shortcut {
    position: absolute;
    right: auto;
    bottom: auto;
    --shortcut-width: clamp(96px, 28vw, 108px);
    width: var(--shortcut-width);
    min-height: 0;
    gap: 4px;
    padding: 2px 3px;
    border-radius: 8px;
  }

  .shortcut-about { left: clamp(0px, 2%, calc(100% - var(--shortcut-width) - 4px)); top: 4%; }
  .shortcut-projects { left: clamp(0px, 36%, calc(100% - var(--shortcut-width) - 4px)); top: 19%; }
  .shortcut-resume { left: clamp(0px, 70%, calc(100% - var(--shortcut-width) - 4px)); top: 4%; }
  .shortcut-contact { left: clamp(0px, 2%, calc(100% - var(--shortcut-width) - 4px)); top: 27%; }
  .shortcut-bachelorarbeit { left: clamp(0px, 34%, calc(100% - var(--shortcut-width) - 4px)); top: 45%; }
  .shortcut-photos { left: clamp(0px, 74%, calc(100% - var(--shortcut-width) - 4px)); top: 30%; }
  .shortcut-mavi { left: clamp(0px, 68%, calc(100% - var(--shortcut-width) - 4px)); top: 54%; }
  .shortcut-konradai { left: clamp(0px, 34%, calc(100% - var(--shortcut-width) - 4px)); top: 72%; }
  .shortcut-aeb { left: clamp(0px, 0%, calc(100% - var(--shortcut-width) - 4px)); top: 52%; }
  .shortcut-tms { left: clamp(0px, 0%, calc(100% - var(--shortcut-width) - 4px)); top: 78%; }
  .shortcut-mercedes-internship { left: clamp(0px, 72%, calc(100% - var(--shortcut-width) - 4px)); top: 80%; }

  .shortcut-icon {
    width: 56px;
    height: 56px;
    border-radius: 13px;
  }

  .shortcut-label {
    max-width: 108px;
    font-size: 11px;
    line-height: 1.15;
  }

  .shortcut-bachelorarbeit .shortcut-label {
    font-size: 11px;
  }

  .shortcut-mercedes-internship .shortcut-label {
    font-size: 11px;
  }

  .portfolio-desktop:has(.app-window) .legal-credit {
    display: none;
  }

  .app-window,
  .window-about,
  .window-projects,
  .window-resume,
  .window-contact,
  .window-bachelorarbeit,
  .window-mercedes-internship,
  .window-photos {
    top: auto;
    bottom: 6px;
    left: 7px;
    width: calc(100% - 14px);
    max-height: calc(100svh - 160px);
    border-radius: 14px;
  }

  .window-legal {
    top: auto;
    bottom: 6px;
    left: 7px;
    width: calc(100% - 14px);
    max-height: calc(100svh - 160px);
    border-radius: 14px;
  }

  .app-window.is-maximized {
    top: 10px !important;
    right: 10px !important;
    bottom: 10px;
    left: 10px !important;
    width: auto !important;
    max-height: none;
  }

  .window-title {
    max-width: calc(100% - 144px);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .window-controls {
    left: 8px;
    gap: 0;
  }

  .window-controls button {
    position: relative;
    width: 32px;
    height: 32px;
    flex: 0 0 32px;
    background: transparent !important;
    border-radius: 50%;
    touch-action: manipulation;
  }

  .window-controls button::before {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 12px;
    height: 12px;
    background: #25272a;
    border-radius: 50%;
    content: '';
    transform: translate(-50%, -50%);
  }

  .window-controls button:nth-child(2)::before {
    width: 10px;
    height: 10px;
    background: #9c9d9c;
    border-radius: 2px;
  }

  .image-viewer-overlay {
    padding: 14px;
  }

  .image-viewer-window {
    width: calc(100vw - 28px);
    max-height: 82svh;
  }

  .image-viewer-content img {
    max-height: calc(82svh - 84px);
  }

  .window-index {
    display: none;
  }

  .about-content,
  .contact-content {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 19px;
  }

  .photos-content {
    padding: 19px;
  }

  .photos-folder-heading {
    align-items: flex-start;
  }

  .photos-folder-heading h2 {
    font-size: calc(26px + 1pt);
  }

  .photos-empty-state {
    padding: 20px;
  }

  .about-photo {
    min-height: 220px;
    max-height: 31vh;
  }

  .about-copy {
    padding: 0;
  }

  .about-copy h2,
  .project-heading h2,
  .resume-heading h2,
  .contact-heading h2 {
    font-size: calc((37px + 2px) + 1pt);
  }

  .about-copy p {
    margin: 5px 0;
  }

  .about-meta {
    margin: 9px 0 13px;
  }

  .projects-content {
    grid-template-columns: 1fr;
    grid-template-rows: auto minmax(0, 1fr);
    height: min(72svh, 680px);
  }

  .project-sidebar {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 2px;
    padding: 14px 12px 8px;
    border-right: 0;
    border-bottom: 1px solid #e7e6e1;
  }

  .project-sidebar .eyebrow {
    grid-column: 1 / -1;
    margin: 0 0 5px 4px;
  }

  .project-nav-item {
    grid-template-columns: 4px 1fr;
    gap: 6px;
    padding: 8px 5px;
    font-size: calc((8px + 2px) + 1pt) !important;
  }

  .project-folder-nav-item {
    grid-template-columns: 7px minmax(0, 1fr);
  }

  .nav-arrow,
  .sidebar-footnote {
    display: none;
  }

  .project-detail {
    padding: 17px 16px 13px;
  }

  .case-section {
    grid-template-columns: 1fr;
    grid-template-areas:
      "eyebrow"
      "title"
      "copy"
      "images";
    padding: 24px 0;
  }

  .case-copy h3,
  .gallery-heading h3 {
    font-size: calc((26px + 2px) + 1pt);
  }

  .gallery-grid {
    grid-template-columns: 1fr;
  }

  .project-heading {
    flex-direction: column;
    align-items: flex-start;
    margin-bottom: 14px;
  }

  .project-heading h2 {
    font-size: calc((34px + 2px) + 1pt);
  }

  .project-description {
    margin: 9px 0 12px;
    font-size: calc((10px + 2px) + 1pt);
  }

  .experiment-link {
    flex-direction: column;
    align-items: flex-start;
    min-height: 76px;
    gap: 10px;
    padding: 14px 0;
  }

  .experiment-link h3 {
    font-size: calc(16px + 1pt);
  }

  .experiment-link-action {
    align-self: flex-end;
    font-size: calc(9px + 1pt);
  }

  .project-preview {
    height: clamp(155px, 25vh, 220px);
  }

  .coming-soon-folder-heading {
    align-items: flex-start;
    gap: 12px;
  }

  .coming-soon-folder-heading h3 {
    font-size: calc(20px + 1pt);
  }

  .coming-soon-folder-heading p,
  .coming-soon-file-copy p {
    font-size: calc(12px + 1pt);
  }

  .coming-soon-file {
    grid-template-columns: 21px minmax(0, 1fr);
    gap: 11px;
  }

  .coming-soon-icon {
    width: 21px;
    height: 21px;
    border-radius: 6px;
  }

  .coming-soon-icon svg {
    width: 13px;
    height: 13px;
  }

  .coming-soon-file-copy h3 {
    font-size: calc(13px + 1pt);
  }

  .bachelorarbeit-content {
    min-height: 260px;
    padding: 32px 22px;
  }

  .visit-link {
    margin-top: 19px;
    font-size: calc((8px + 2px) + 1pt);
  }

  .resume-content {
    padding: 22px 19px;
  }

  .resume-summary {
    margin-bottom: 17px;
  }

  .resume-columns {
    grid-template-columns: 1fr;
    gap: 16px;
    padding-top: 15px;
  }

  .resume-entry {
    font-size: calc((8px + 2px) + 1pt);
  }

  .resume-entry strong {
    font-size: calc((9px + 2px) + 1pt);
  }

  .resume-entry > span:last-child {
    font-size: calc((8px + 2px) + 1pt);
  }

  .skills-row {
    gap: 5px;
  }

  .skills-row span {
    padding: 5px 7px;
    font-size: calc((7px + 2px) + 1pt);
  }

  .contact-content {
    gap: 17px;
  }

  .contact-heading h2 {
    margin: 10px 0;
  }

  .contact-heading p {
    margin-bottom: 13px;
  }

  .linkedin-link {
    margin-top: 11px;
  }

  .desktop-footer {
    bottom: calc(8px + env(safe-area-inset-bottom));
    gap: 5px;
    padding: 6px 8px;
    border-radius: 12px;
  }

  .dock-icon {
    width: 56px;
    height: 56px;
    border-radius: 14px;
  }

  .dock-icon.dock-profile {
    border-radius: 12px;
  }

  .legal-editor-toolbar {
    padding: 10px 15px;
  }

  .legal-editor pre {
    padding: 18px 16px 26px;
    font-size: calc(10px + 1pt);
  }

  .legal-credit {
    right: 0;
    bottom: calc(86px + env(safe-area-inset-bottom));
    left: 0;
    justify-content: center;
    font-size: calc(9px + 1pt);
  }

}

@media (max-width: 390px) {
  .window-controls {
    left: 10px;
  }

  .window-title {
    font-size: calc((9px + 2px) + 1pt);
  }

  .project-sidebar {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 360px) {
  .project-heading {
    flex-direction: column;
    gap: 8px;
  }
}

@media (max-width: 760px) and (max-height: 600px) {
  .desktop-shortcut {
    --shortcut-width: 96px;
  }

  .shortcut-about { top: 0; }
  .shortcut-contact { top: 25%; }
  .shortcut-aeb { top: 50%; }
  .shortcut-tms { top: clamp(0px, 75%, calc(100% - 100px)); }
  .shortcut-projects { top: 12%; }
  .shortcut-bachelorarbeit { top: 42%; }
  .shortcut-konradai { top: 70%; }
  .shortcut-resume { top: 1%; }
  .shortcut-photos { top: 26%; }
  .shortcut-mavi { top: 52%; }
  .shortcut-mercedes-internship { top: clamp(0px, 74%, calc(100% - 100px)); }

  .shortcut-icon {
    width: 48px;
    height: 48px;
  }

  .shortcut-label,
  .shortcut-bachelorarbeit .shortcut-label,
  .shortcut-mercedes-internship .shortcut-label {
    font-size: 10px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .portfolio-desktop *,
  .portfolio-desktop *::before,
  .portfolio-desktop *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }

  .xmas-snowflake {
    display: none;
  }

}
</style>
