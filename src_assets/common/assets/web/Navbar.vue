<template>
  <nav class="navbar navbar-light navbar-expand-lg navbar-background header sticky-top shadow-sm">
    <div class="container">
      <a class="navbar-brand d-flex align-items-center" href="./" title="Sunshine + VDA fork">
        <img src="/images/logo-apollo-45.png" height="36" alt="Sunshine + VDA fork">
        <span class="ms-2 fw-bold text-dark fs-5">Sunshine + VDA</span>
      </a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
              aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav ms-auto mb-2 mb-lg-0 align-items-lg-center gap-lg-1">
          <li class="nav-item">
            <a class="nav-link" href="./"><i class="fas fa-fw fa-home"></i> {{ $t('navbar.home') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="./pin"><i class="fas fa-fw fa-unlock"></i> {{ $t('navbar.pin') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="./apps"><i class="fas fa-fw fa-stream"></i> {{ $t('navbar.applications') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="./config"><i class="fas fa-fw fa-cog"></i> {{ $t('navbar.configuration') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="./password"><i class="fas fa-fw fa-user-shield"></i> {{ $t('navbar.password') }}</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" href="./troubleshooting"><i class="fas fa-fw fa-info"></i> {{ $t('navbar.troubleshoot') }}</a>
          </li>
          <li class="nav-item ms-lg-2">
            <ThemeToggle/>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script>
import ThemeToggle from './ThemeToggle.vue'

export default {
  components: { ThemeToggle },
  created() {
    console.log("Header mounted!")
  },
  mounted() {
    const path = document.location.pathname;
    const links = document.querySelectorAll(".header .nav-link[href]");
    for (const el of links) {
      const href = el.getAttribute("href").replace(/^\.\//, "/");
      if (path === href || (href === "/" && (path === "/" || path === "/index.html"))) {
        el.classList.add("active");
      }
    }
  }
}
</script>

<style>
.navbar-background {
  background-color: #ffc400;
  border-bottom: 1px solid rgba(0, 0, 0, 0.08);
}

.header .nav-link {
  color: rgba(24, 24, 27, 0.78) !important;
  border-radius: 8px;
  padding: 0.45rem 0.75rem !important;
  font-weight: 500;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.header .nav-link.active {
  color: #18181b !important;
  background-color: rgba(0, 0, 0, 0.11);
  font-weight: 600;
}

.header .nav-link:hover {
  color: #18181b !important;
  background-color: rgba(0, 0, 0, 0.07);
}

.header .navbar-toggler {
  color: rgba(var(--bs-dark-rgb), .75) !important;
  border: 1px solid rgba(var(--bs-dark-rgb), 0.2) !important;
  border-radius: 8px;
  min-height: 40px;
}

.header .navbar-toggler-icon {
  --bs-navbar-toggler-icon-bg: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 30 30'%3e%3cpath stroke='rgba%2824, 24, 27, 0.85%29' stroke-linecap='round' stroke-miterlimit='10' stroke-width='2' d='M4 7h22M4 15h22M4 23h22'/%3e%3c/svg%3e") !important;
}

.form-control::placeholder {
  opacity: 0.5;
}
</style>
