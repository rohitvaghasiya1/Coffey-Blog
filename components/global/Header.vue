<template>
 <!-- Header -->
  <header id="site_header" class="header">
      <div class="header-content clearfix">

          <!-- Text Logo -->
          <div class="text-logo">
              <nuxt-link to="/">
                  <div class="logo-symbol">C</div>
                  <div class="logo-text">Coffey<span>.</span></div>
              </nuxt-link>
          </div>
          <!-- /Text Logo -->

          <!-- Navigation -->
          <div class="site-nav mobile-menu-hide">
              <ul class="leven-classic-menu site-main-menu">

                      <li class="menu-item">
                        <nuxt-link to="/">Home</nuxt-link>
                      </li>
                      <li class="menu-item">
                        <nuxt-link to="/portfolio">Portfolio</nuxt-link>
                      </li>
                      <li class="menu-item">
                          <nuxt-link to="/blog">Blog</nuxt-link>
                      </li>
                      <li class="menu-item">
                          <nuxt-link to="/contact">Contact</nuxt-link>
                      </li>
              </ul>
          </div>


          <!-- Mobile Menu Toggle -->
          <a class="menu-toggle mobile-visible">
              <i class="fa fa-bars"></i>
          </a>
          <!-- Mobile Menu Toggle -->
      </div>
  </header>
  <!-- /Header -->
</template>

<script>
export default {
  name: 'Header'
}
</script>

<style lang="postcss" scoped>
.scrim-bg {
  &::before {
    content: '';
    z-index: -1;
    background-color: var(--bg);
    @apply absolute bottom-0 inset-x-0 h-12 mb-4 transition-colors duration-200 ease-in-out;
  }
  &::after {
    content: '';
    z-index: -1;
    opacity: 1;
    animation: fadeIn1 500ms ease-in-out;
    @apply pointer-events-none absolute bottom-0 inset-x-0 h-16 -mb-12;
    background: linear-gradient(to bottom, #111827, cubic-bezier(0.15, 0, 0.45, 1), transparent);
  }
}
.nuxt-link-exact-active {
  @apply text-gray-200 border-gray-400 bg-gray-800 bg-opacity-25 cursor-default;
}

.light-mode {
  & .scrim-bg {
    &::after {
      animation-name: fadeIn2;
      background: linear-gradient(to bottom, #e5e7eb, cubic-bezier(0.15, 0, 0.45, 1), transparent);
    }
  }
  & .nuxt-link-exact-active {
    @apply text-primary-700 border-gray-600 bg-gray-100;
  }
}

/* Need two because of smoother switching between color modes */
@keyframes fadeIn1 {
  from { opacity: 0; }
  to { opacity: 1; }
}
@keyframes fadeIn2 {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>
