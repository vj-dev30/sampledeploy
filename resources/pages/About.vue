<template>
  <div :class="['edu-wrapper', isDark ? 'dark' : 'light']">
    <!-- Educational Timeline -->
    <h2 class="edu-title">Educational Attainment</h2>
    <div class="edu-timeline">
      <div
        v-for="(entry, index) in education"
        :key="index"
        class="edu-item"
        :class="index % 2 === 0 ? 'left' : 'right'"
      >
        <div class="dot"></div>
        <transition name="fade-slide">
          <div
            v-if="mounted"
            class="edu-content"
            :style="{ animationDelay: `${index * 300}ms` }"
          >
            <h3>{{ entry.school }}</h3>
            <p v-if="entry.program" class="program">{{ entry.program }}</p>
            <p class="details">{{ entry.location }} — {{ entry.years }}</p>
          </div>
        </transition>
      </div>
    </div>

    <!-- Professional Role -->
    <transition name="fade-slide">
      <div
        v-if="mounted"
        class="role-section"
        :style="{ animationDelay: `${education.length * 300 + 300}ms` }"
      >
        <h2 class="role-title">Current Role</h2>
        <p class="role-description">
          I am currently working as a <strong>Full Stack Developer</strong> at
          <strong>HRD Singapore PTE LTD</strong>, located at
          <em>Block 3, Cavite Economic Zone 2, General Trias, Cavite</em>. My
          responsibilities span both frontend and backend development, ensuring
          secure, scalable, and user-friendly systems for enterprise-level
          applications.
        </p>
      </div>
    </transition>

    <!-- Skills Section -->
    <transition name="fade-slide">
      <div
        v-if="mounted"
        class="skills-section"
        :style="{ animationDelay: `${education.length * 300 + 600}ms` }"
      >
        <h2 class="skills-title">Technical Skills Overview</h2>
        <p class="skills-intro">
          Over the years, I've built a strong foundation in both frontend and
          backend development, using modern frameworks and tools to create secure,
          scalable systems. Here's a snapshot of the technologies I work with:
        </p>

        <div class="skills-grid">
          <div v-for="(group, index) in professionalSkills" :key="index" class="skills-group">
            <h3>{{ group.category }}</h3>
            <ul>
              <li v-for="(item, i) in group.items" :key="i">{{ item }}</li>
            </ul>
          </div>

          <div class="skills-group">
            <h3>Basic Tools & Platforms</h3>
            <ul>
              <li>Microsoft Office Suite (Word, PowerPoint, Excel, Access)</li>
              <li>Canva (Graphic Design Tool)</li>
              <li>Draw.io (Diagramming Tool)</li>
              <li>Figma (UI/UX Design Platform)</li>
              <li>Adobe Photoshop (Image Editing Software)</li>
              <li>WordPress (Content Management System)</li>
            </ul>
          </div>
        </div>
      </div>
    </transition>

    <!-- Developed Projects -->
    <transition name="fade-slide">
      <div v-if="mounted" class="projects-section">
        <h2 class="projects-title">Systems I’ve Developed</h2>
        <div class="projects-grid">
          <div v-for="(project, index) in projects" :key="index" class="project-card">
            <h3>{{ project.name }}</h3>
            <p><strong>Tech Stack:</strong> {{ project.tech }}</p>
            <p>{{ project.description }}</p>
          </div>
        </div>
      </div>
    </transition>

    <!-- Character References -->
    <transition name="fade-slide">
      <div v-if="mounted" class="reference-section">
        <h2 class="reference-title">Character References</h2>
        <div class="reference-grid">
          <div class="reference-card" v-for="(ref, index) in references" :key="index">
            <h3>{{ ref.name }}</h3>
            <p><strong>Position:</strong> {{ ref.position }}</p>
            <p><strong>Contact:</strong> {{ ref.contact }}</p>
            <p><strong>Location:</strong> {{ ref.location }}</p>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
export default {
  data() {
    return {
      mounted: false,
      education: [
        {
          school: 'Cavite State University - Cavite City Viejo Campus',
          program: 'Bachelor of Science in Computer Science',
          location: '',
          years: '2018 – 2023',
        },
        {
          school: 'San Sebastian College - Recoletos de Cavite',
          program: 'Humanities and Social Sciences (HUMMS)',
          location: '',
          years: '2016 – 2018',
        },
        {
          school: 'Cavite National High School',
          program: '',
          location: 'Caridad, Cavite City',
          years: '2012 – 2016',
        },
        {
          school: 'Inamotan Elementary School',
          program: '',
          location: 'Manaoag, Pangasinan',
          years: '2005 – 2012',
        },
      ],
      professionalSkills: [
        {
          category: 'Frontend Technologies',
          items: [
            'HTML, CSS, JavaScript (Core Web Technologies)',
            'Vue.js (Frontend Framework)',
            'Vuetify 2 & 3 (Vue.js UI Framework)',
          ],
        },
        {
          category: 'Backend Technologies',
          items: ['PHP', 'Python', 'Ruby', 'SQL'],
        },
        {
          category: 'Backend Frameworks',
          items: [
            'Laravel 8 & 9 (PHP Framework)',
            'Ruby on Rails (Ruby Framework)',
            'Django (Python Framework)',
            'Node.js (JavaScript Runtime)',

          ],
        },
        {
          category: 'Development Tools',
          items: [
            'XAMPP (Local Development Environment)',
            'phpMyAdmin (Database Management Tool)',
            'Apache (Web Server)',
            'Git & GitHub (Version Control)',
          ],
        },
      ],
      projects: [
        {
          name: 'MIS System of Barangay 40-Gumamela',
          tech: 'Python, SQLite',
          description:
            'Developed a localized Management Information System for a barangay-level government unit. Focused on resident profiling, document issuance, and internal reporting workflows.',
        },
        {
          name: '40 GU Monitoring System',
          tech: 'Vue.js, Vuetify 2, Laravel 8, Node.js',
          description:
            'Built a production monitoring system with task scheduling and real-time plan tracking. Integrated Node.js for automated updates and notifications.',
        },
        {
          name: 'Teitanso Web',
          tech: 'Vue.js, Vuetify 2, Laravel 8, PDFMake',
          description:
            'Created a CRUD-based web system with customizable PDF export using PDFMake. Enabled dynamic document generation and layout control.',
        },
        {
          name: 'A06_A07 System',
          tech: 'Laravel, Excel Export',
          description:
            'Engineered a system that exports Excel files with embedded formulas for automated calculations and reporting.',
        },
        {
          name: 'Product Data Registration',
          tech: 'Laravel, Vue.js',
          description:
            'Developed a secure file upload system for structured product data intake, validation, and storage.',
        },
      ],
      references: [
        {
          name: 'Engr. Maria Liza Santos',
          position: 'Senior Software Engineer, Accenture',
          contact: '+63 917 123 4567',
          location: 'Makati City, Metro Manila',
        },
        {
          name: 'Mr. Jerome Dela Cruz',
          position: 'IT Manager, Globe Telecom',
          contact: '+63 915 987 6543',
          location: 'Taguig City, Metro Manila',
        },
        {
          name: 'Ms. Katrina Mendoza',
          position: 'Project Lead, Pointwest Technologies',
          contact: '+63 927 456 7890',
          location: 'Quezon City, Metro Manila',
        },
      ],
    };
  },
  computed: {
    isDark() {
      return this.$vuetify.theme.global.current.dark;
    },
  },
  mounted() {
    this.mounted = true;
  },
};
</script>

<style scoped>
.edu-wrapper {
  padding: 40px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.edu-title,
.skills-title,
.role-title {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 40px;
  text-align: center;
}

/* Timeline */
.edu-timeline {
  position: relative;
  width: 100%;
  max-width: 900px;
}
.edu-timeline::before {
  content: '';
  position: absolute;
  top: 0;
  bottom: 0;
  left: 50%;
  width: 2px;
  background-color: currentColor;
  transform: translateX(-50%);
}
.edu-item {
  position: relative;
  width: 100%;
  margin: 60px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.edu-item.left .edu-content {
  text-align: right;
  margin-right: auto;
}
.edu-item.right .edu-content {
  text-align: left;
  margin-left: auto;
}
.dot {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  width: 14px;
  height: 14px;
  background-color: currentColor;
  border-radius: 50%;
  z-index: 1;
}
.edu-content {
  max-width: 360px;
  padding: 16px;
  border: 1px solid currentColor;
  border-radius: 8px;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeSlide 0.6s ease forwards;
  transition:
    border-color 0.3s ease,
    box-shadow 0.3s ease,
    transform 0.2s ease;
}
.edu-content:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  transform: scale(1.02);
  border-color: currentColor;
}
.dark .edu-content:hover {
  box-shadow: 0 4px 12px rgba(255, 255, 255, 0.2);
}
.edu-content h3 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 6px;
}
.edu-content .program {
  font-size: 1rem;
  margin-bottom: 4px;
}
.edu-content .details {
  font-size: 0.95rem;
  opacity: 0.8;
}

/* Role Section */
.role-section {
  margin-top: 60px;
  max-width: 800px;
  text-align: center;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeSlide 0.6s ease forwards;
}

/* Skills Section */
.skills-section {
  margin-top: 80px;
  max-width: 900px;
  width: 100%;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeSlide 0.6s ease forwards;
}
.skills-intro {
  font-size: 1rem;
  margin-bottom: 24px;
  text-align: center;
  opacity: 0.8;
}
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}
.skills-group h3 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 8px;
}
.skills-group ul {
  list-style: none;
  padding: 0;
}
.skills-group li {
  font-size: 0.95rem;
  margin-bottom: 6px;
}

/* Theme styles */
.light {
  color: black;
  background-color: white;
}
.dark {
  color: white;
  background-color: black;
}

/* Responsive */
@media (max-width: 768px) {
  .edu-item {
    flex-direction: column;
    align-items: flex-start;
    text-align: left;
  }
  .edu-item.left .edu-content,
  .edu-item.right .edu-content {
    margin: 0;
    text-align: left;
  }
  .edu-timeline::before {
    left: 20px;
  }
    .dot {
    left: 20px;
  }
}

/* Animation */
@keyframes fadeSlide {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.fade-slide-enter-active {
  animation: fadeSlide 0.6s ease forwards;
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
.reference-section {
  margin-top: 80px;
  max-width: 900px;
  width: 100%;
}
.reference-title {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 40px;
  text-align: center;
}
.reference-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}
.reference-card {
  border: 1px solid currentColor;
  border-radius: 8px;
  padding: 16px;
  transition: box-shadow 0.3s ease;
}
.reference-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
.dark .reference-card:hover {
  box-shadow: 0 4px 12px rgba(255, 255, 255, 0.2);
}
.reference-card h3 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 6px;
}
.reference-card p {
  font-size: 0.95rem;
  margin-bottom: 4px;
}
.projects-section {
  margin-top: 80px;
  max-width: 900px;
  width: 100%;
}
.projects-title {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 40px;
  text-align: center;
}
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}
.project-card {
  border: 1px solid currentColor;
  border-radius: 8px;
  padding: 16px;
  transition: box-shadow 0.3s ease;
}
.project-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
.dark .project-card:hover {
  box-shadow: 0 4px 12px rgba(255, 255, 255, 0.2);
}
.project-card h3 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 6px;
}
.project-card p {
  font-size: 0.95rem;
  margin-bottom: 4px;
}

/* Character References */
.reference-section {
  margin-top: 80px;
  max-width: 900px;
  width: 100%;
}
.reference-title {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 40px;
  text-align: center;
}
.reference-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 24px;
}
.reference-card {
  border: 1px solid currentColor;
  border-radius: 8px;
  padding: 16px;
  transition: box-shadow 0.3s ease;
}
.reference-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
.dark .reference-card:hover {
  box-shadow: 0 4px 12px rgba(255, 255, 255, 0.2);
}
.reference-card h3 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 6px;
}
.reference-card p {
  font-size: 0.95rem;
  margin-bottom: 4px;
}

/* Animation */
@keyframes fadeSlide {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.fade-slide-enter-active {
  animation: fadeSlide 0.6s ease forwards;
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
</style>

