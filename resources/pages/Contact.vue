<template>
  <transition name="fade-page">
    <div :class="['contact-wrapper', isDark ? 'dark' : 'light']">
      <div class="contact-container">
        <!-- Left Message -->
        <div class="contact-message">
          <h2>Get in Touch</h2>
          <p class="intro">
            I'd like to hear from you!<br />
            If you have any inquiries or just want to say hi, please use the contact form.
          </p>
          <div class="contact-info">
            <p>
              <strong><v-icon class="icon">mdi-email</v-icon></strong>
              valdes.davidson@gmail.com
            </p>
            <div class="social-icons">
              <v-icon class="icon">mdi-instagram</v-icon>
              <v-icon class="icon">mdi-facebook</v-icon>
              <v-icon class="icon">mdi-twitter</v-icon>
            </div>
          </div>
        </div>

        <!-- Right Form -->
        <form class="contact-form">
          <div class="form-row">
            <input type="text" placeholder="First Name" />
            <input type="text" placeholder="Last Name" />
          </div>
          <input type="email" placeholder="Email" />
          <textarea placeholder="Message"></textarea>
          <button type="submit" :class="isDark ? 'btn-light' : 'btn-dark'">Send</button>
        </form>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  computed: {
    isDark() {
      return this.$vuetify.theme.global.current.dark;
    },
  },
};
</script>

<style scoped>
/* Page transition */
.fade-page-enter-active {
  animation: fadeIn 0.6s ease forwards;
}
.fade-page-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.contact-wrapper {
  min-height: 90vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: var(--bg);
  color: var(--text);
  padding: 20px;
}
.contact-container {
  display: flex;
  flex-wrap: wrap;
  max-width: 800px;
  width: 100%;
  gap: 32px;
  justify-content: center;
  align-items: center;
}
.contact-message {
  flex: 1;
  min-width: 260px;
}
.contact-message h2 {
  font-size: 1.8rem;
  margin-bottom: 12px;
}
.contact-message .intro {
  font-size: 0.95rem;
  margin-bottom: 20px;
  line-height: 1.5;
}
.contact-info p {
  font-size: 0.9rem;
  margin-bottom: 10px;
}
.social-icons {
  display: flex;
  gap: 12px;
  margin-top: 8px;
}
.icon {
  font-size: 1.4rem;
  margin-right: 6px;
}

.contact-form {
  flex: 1;
  min-width: 260px;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.form-row {
  display: flex;
  gap: 14px;
}
input,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid var(--border);
  border-radius: 6px;
  background-color: var(--input-bg);
  color: var(--text);
  font-size: 0.9rem;
}
textarea {
  min-height: 100px;
  resize: vertical;
}

/* Button Themes */
button {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s ease;
}
.btn-dark {
  background-color: #000;
  color: #fff;
}
.btn-dark:hover {
  background-color: #222;
}
.btn-light {
  background-color: #fff;
  color: #000;
  border: 1px solid #ccc;
}
.btn-light:hover {
  background-color: #f0f0f0;
}

/* Theme Variables */
.light {
  --bg: #ffffff;
  --text: #222222;
  --border: #cccccc;
  --input-bg: #f9f9f9;
}
.dark {
  --bg: #121212;
  --text: #f0f0f0;
  --border: #444444;
  --input-bg: #1e1e1e;
}

/* Responsive */
@media (max-width: 768px) {
  .contact-container {
    flex-direction: column;
  }
  .form-row {
    flex-direction: column;
  }
}
</style>
