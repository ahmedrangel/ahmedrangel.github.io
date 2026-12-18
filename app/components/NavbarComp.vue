<script setup>
const lang = useState("lang");

const colorMode = useColorMode();
const dark = ref(colorMode.preference === "dark");

const setLang = (code) => {
  locale.lang.set(code);
  lang.value = code;
};

const nav = ref("nav");
const scrolledDown = ref(false);

const toggleTheme = () => {
  colorMode.preference = colorMode.preference === "dark" ? "light" : "dark";
  dark.value = colorMode.preference === "dark";
};

onMounted(() => {
  locale.lang.init();
  lang.value = locale.lang.get();
  dark.value = colorMode.preference === "dark";
  const scrollFunction = () => {
    scrolledDown.value = ((document.body.scrollTop > 10 || document.documentElement.scrollTop > 10) || (window.innerWidth < 767));
  };

  scrollFunction();
  window.onscroll = () => scrollFunction();
});
</script>

<template>
  <nav id="navbar" ref="nav" class="navbar navbar-expand-lg px-4 py-2 fixed-top smart-scroll fw-bold" :class="scrolledDown ? 'nav-bg border-bottom shadow' : ''">
    <NuxtLink class="navbar-brand py-0" to="/">
      <span>{{ t("name_abreviated") }}</span>
    </NuxtLink>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#collapsibleNavbar" aria-controls="collapsibleNavbar" :aria-label="t('toggle_navigation')">
      <span class="navbar-toggler-icon" />
    </button>
    <div id="collapsibleNavbar" ref="collapsibleNav" class="collapse navbar-collapse">
      <ul class="navbar-nav ms-auto align-items-center d-flex gap-2">
        <li class="nav-item">
          <NuxtLink class="nav-link" to="/#about" @click="collapseNav()">
            <span>{{ t("about") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item">
          <NuxtLink class="nav-link" to="/#work-experience" @click="collapseNav()">
            <span>{{ t("work_experience") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item">
          <NuxtLink class="nav-link" to="/#skills" @click="collapseNav()">
            <span>{{ t("skills") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item">
          <NuxtLink class="nav-link" to="/#projects" @click="collapseNav()">
            <span>{{ t("projects") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item">
          <NuxtLink class="nav-link" to="/#open-source-contributions" @click="collapseNav()">
            <span>{{ t("contributions") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item">
          <NuxtLink class="nav-link" :to="`/${lang === 'es' ? INFO.resume.es : INFO.resume.en}`" target="_blank" external rel="noopener noreferrer" @click="collapseNav()">
            <span>{{ t("resume") }}</span>
          </NuxtLink>
        </li>
        <li class="nav-item dropdown text-center">
          <button id="navbardrop" class="nav-link dropdown-toggle border-0 bg-transparent" type="button" data-bs-toggle="dropdown" aria-expanded="false">
            {{ t("lang").toUpperCase() }}
          </button>
          <div class="dropdown-menu">
            <button class="dropdown-item" type="button" @click="setLang('es')">ES</button>
            <button class="dropdown-item" type="button" @click="setLang('en')">EN</button>
          </div>
        </li>
        <li class="nav-item align-self-center">
          <div class="form-check form-switch p-0 m-0">
            <input id="flexSwitchCheckChecked" v-model="dark" class="form-check-input p-0 m-0 dark-mode-input" type="checkbox" @change="toggleTheme()">
            <span class="slider" />
            <label class="form-check-label visually-hidden" for="flexSwitchCheckChecked">{{ t("toggle_theme") }}</label>
          </div>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script>
export default {
  methods: {
    collapseNav () {
      if (this.$refs.collapsibleNav.classList.contains("show")) {
        this.$nuxt.$bootstrap.toogleCollapse(this.$refs.collapsibleNav);
      }
    }
  }
};
</script>
