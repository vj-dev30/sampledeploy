<template>
  <v-app>
    <!-- Custom Cursor -->
    <div id="custom-cursor" :class="[isDark ? 'cursor-white' : 'cursor-black']"></div>

    <!-- Navigation Drawer for Mobile -->
    <v-navigation-drawer
      v-model="drawer"
      temporary
      class="d-sm-none"
      transition="slide-x-transition"
    >
      <v-list>
        <v-list-item class="d-sm-none">
          <transition name="text-fade-slide">
            <v-list-item-title v-if="mounted" class="text-h6 font-weight-bold">
              Adeline Palmerston
            </v-list-item-title>
          </transition>
        </v-list-item>

        <v-list-item
          v-for="(link, index) in navLinks"
          :key="index"
          :to="link.to"
          @click="drawer = false"
          :prepend-icon="link.icon"
        >
          <transition name="text-fade-slide">
            <v-list-item-title v-if="mounted">{{ link.text }}</v-list-item-title>
          </transition>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- App Bar -->
    <v-app-bar
      app
      flat
      height="64"
      :class="[isDark ? 'bg-grey-darken-4' : 'bg-grey-lighten-4', 'px-4']"
    >
      <!-- Mobile Menu Icon -->
      <v-app-bar-nav-icon class="d-sm-none" @click="drawer = !drawer">
        <v-icon :color="iconColor">mdi-menu</v-icon>
      </v-app-bar-nav-icon>

      <!-- Theme Toggle -->
      <v-btn icon @click="toggleTheme" class="ml-2">
        <v-icon :color="iconColor">
          {{ isDark ? 'mdi-white-balance-sunny' : 'mdi-weather-night' }}
        </v-icon>
      </v-btn>

      <!-- Desktop Title -->
      <transition name="text-fade-slide">
        <v-toolbar-title v-if="mounted" :class="titleClass" class="d-none d-sm-block">
          Adeline Palmerston
        </v-toolbar-title>
      </transition>

      <v-spacer />

      <!-- Desktop Navigation Links -->
      <div class="d-none d-sm-flex">
        <template v-for="(link, index) in navLinks" :key="index">
          <v-btn
            :to="link.to"
            variant="text"
            class="nav-link"
            :class="navLinkClass"
          >
            <v-icon start>{{ link.icon }}</v-icon>
            <transition name="text-fade-slide">
              <span v-if="mounted">{{ link.text }}</span>
            </transition>
          </v-btn>
        </template>
      </div>
    </v-app-bar>

    <!-- Page Content -->
    <v-main>
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </v-main>
  </v-app>
</template>

<script>
export default {
  data() {
    return {
      drawer: false,
      mounted: false,
      navLinks: [
        { text: 'Home', to: '/', icon: 'mdi-home' },
        // { text: 'Dashboard', to: '/dashboard', icon: 'mdi-view-dashboard' },
        { text: 'About Me', to: '/about', icon: 'mdi-account-circle' },
        { text: 'Contact', to: '/contact', icon: 'mdi-email' },
      ],
    };
  },
  computed: {
    isDark() {
      return this.$vuetify.theme.global.current.dark;
    },
    titleClass() {
      return {
        'text-uppercase': true,
        'font-weight-bold': true,
        'text-white': this.isDark,
        'text-black': !this.isDark,
      };
    },
    navLinkClass() {
      return {
        'text-uppercase': true,
        'font-weight-medium': true,
        'text-white': this.isDark,
        'text-black': !this.isDark,
        'ml-4': true,
      };
    },
    iconColor() {
      return this.isDark ? 'white' : 'black';
    },
  },
  mounted() {
    this.mounted = true;
    window.addEventListener('mousemove', this.moveCursor);
    document.addEventListener('mouseleave', this.hideCursor);
    document.addEventListener('mouseenter', this.showCursor);
    document.addEventListener('visibilitychange', this.handleVisibility);
  },
  beforeUnmount() {
    window.removeEventListener('mousemove', this.moveCursor);
    document.removeEventListener('mouseleave', this.hideCursor);
    document.removeEventListener('mouseenter', this.showCursor);
    document.removeEventListener('visibilitychange', this.handleVisibility);
  },
  methods: {
    toggleTheme() {
      const newTheme = this.isDark ? 'light' : 'dark';
      this.$vuetify.theme.global.name = newTheme;
    },
    handleVisibility() {
      const cursor = document.getElementById('custom-cursor');
      if (cursor) {
        cursor.style.opacity = document.visibilityState === 'visible' ? 1 : 0;
      }
    },
    moveCursor(e) {
      const cursor = document.getElementById('custom-cursor');
      if (cursor) {
        cursor.style.left = `${e.clientX}px`;
        cursor.style.top = `${e.clientY}px`;
        cursor.style.opacity = 1;
      }
    },
    hideCursor() {
      const cursor = document.getElementById('custom-cursor');
      if (cursor) cursor.style.opacity = 0;
    },
    showCursor() {
      const cursor = document.getElementById('custom-cursor');
      if (cursor) cursor.style.opacity = 1;
    },
  },
};
</script>

<style scoped>
/* Page transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3 ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Nav link styling */
.nav-link {
  text-transform: uppercase;
  font-weight: 500;
  letter-spacing: 1px;
  margin-left: 16px;
  border: 1px solid transparent;
  border-radius: 4px;
  padding: 6px 12px;
  transition: border 0.3s ease;
}

/* Hover border effect */
::v-deep(.v-btn.nav-link:hover) {
  border: 1px solid currentColor !important;
}

/* Text fade + slide animation */
.text-fade-slide-enter-active {
  transition: all 0.5s ease;
}
.text-fade-slide-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

/* Custom cursor */
#custom-cursor {
  position: fixed;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  transition: opacity 0.3s ease, transform 0.1s ease;
}
.cursor-white {
  background-color: white;
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.5);
}
.cursor-black {
  background-color: black;
  box-shadow: 0 0 8px rgba(0, 0, 0, 0.5);
}
</style>

<!-- Global styles (not scoped) -->
<style>
html,
* {
  cursor: none !important;
}
.v-application,
.v-app-bar,
.v-main,
.v-navigation-drawer,
.v-toolbar-title,
.v-list-item-title,
.v-btn,
.v-icon,
.text-white,
.text-black {
  transition:
    color 0.4s ease,
    background-color 0.4s ease,
    border-color 0.4s ease;
}
</style>
