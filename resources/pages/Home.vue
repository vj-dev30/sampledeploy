<template>
  <div class="d-flex flex-wrap fill-height">
    <!-- Left: Image Section with Transition -->
    <transition name="fade-slide-left">
      <div
        v-if="mounted"
        class="flex-grow-1 flex-md-50 d-flex align-center justify-center bg-grey-lighten-3"
      >
        <v-img
          :src="image"
          alt="Your Portrait"
          max-width="100%"
          height="100%"
          cover
        />
      </div>
    </transition>

    <!-- Right: Text Section -->
    <div
      v-if="mounted"
      :class="[
        'flex-grow-1',
        'flex-md-50',
        'pa-10',
        'd-flex',
        'flex-column',
        'align-center',
        'justify-center',
        'text-center',
        bgColorClass
      ]"
    >
      <div class="content-wrapper">
        <!-- Title: Each letter slides to the right -->
        <h1 :class="[textColorClass, 'text-h3', 'font-weight-bold', 'mb-4']">
          <span
            v-for="(char, index) in titleChars"
            :key="index"
            class="letter-slide-right"
            :style="{ animationDelay: `${index * 50}ms` }"
          >
          {{ char === ' ' ? '\u00A0' : char }}
          </span>
        </h1>

        <!-- Paragraph: Each letter slides to the right -->
        <p :class="[textColorClass, 'mb-6']">
          <span
            v-for="(char, index) in paragraphChars"
            :key="index"
            class="letter-slide-right"
            :style="{ animationDelay: `${index * 15}ms` }"
          >
        {{ char === ' ' ? '\u00A0' : char }}
        </span>

        </p>

        <!-- Action Buttons -->
        <v-btn :color="buttonColor" class="me-4" variant="outlined">Explore Now</v-btn>
        <v-btn :color="buttonColor" variant="outlined">
          <v-icon start>mdi-play-circle</v-icon> Play Video
        </v-btn>
      </div>

      <!-- Page Indicator -->
      <div class="text-right mt-10">
        <small :class="textColorClass">Page | 01</small>
      </div>
    </div>
  </div>
</template>

<script>
import black from '../../public/images/black.webp';

export default {
  data() {
    return {
      image: black,
      mounted: false,
      title: 'My Portfolio',
      paragraph: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
    };
  },
  computed: {
    titleChars() {
      return this.title.split('');
    },
    paragraphChars() {
      return this.paragraph.split('');
    },
    isDark() {
      return this.$vuetify.theme.global.current.dark;
    },
    textColorClass() {
      return this.isDark ? 'text-white' : 'text-black';
    },
    bgColorClass() {
      return this.isDark ? 'bg-grey-darken-4' : 'bg-grey-lighten-4';
    },
    buttonColor() {
      return this.isDark ? 'white' : 'black';
    },
  },
  mounted() {
    this.mounted = true;
  },
};
</script>

<style scoped>
.fill-height {
  height: 100vh;
}

.flex-md-50 {
  width: 100%;
}
@media (min-width: 960px) {
  .flex-md-50 {
    width: 50%;
  }
}

.content-wrapper {
  max-width: 500px;
}

/* Title underline */
h1 {
  border-bottom: 2px solid currentColor;
  display: inline-block;
  padding-bottom: 4px;
}

/* Image panel transition */
.fade-slide-left-enter-active {
  transition: all 0.6s ease;
}
.fade-slide-left-enter-from {
  opacity: 0;
  transform: translateX(-40px);
}

/* Per-letter slide-to-right animation */
.letter-slide-right {
  display: inline-block;
  opacity: 0;
  transform: translateX(-20px);
  animation: slideRightFade 0.4s ease forwards;
}

@keyframes slideRightFade {
  to {
    opacity: 1;
    transform: translateX(0);
  }
}
</style>
