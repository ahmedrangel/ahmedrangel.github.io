<template>
  <div id="about" class="pt-5">
    <h2 class="h3 fw-bold mb-4" data-aos="fade-right">{{ t("about_me") }}</h2>
    <div class="row align-items-center justify-content-center g-4">
      <div class="col-12 col-md-3 pb-3">
        <div class="ratio ratio-1x1 w-75 w-md-100 mx-auto" data-aos="fade-in" data-aos-duration="900">
          <img
            class="img-fluid w-100 rounded-1 object-fit-cover border border-2 border-primary shadow-sm"
            src="https://avatars.githubusercontent.com/u/50090595?v=4"
            :alt="t('name')"
            width="460"
            height="460"
            fetchpriority="high"
          >
        </div>
      </div>
      <div class="col-12 col-md-9" data-aos="fade-left">
        <p>{{ t("bio") }}</p>
        <div class="row gy-3 align-items-center">
          <div class="col-lg-6 col-md-6 d-flex align-items-center">
            <Icon class="iconify me-2" name="ph:graduation-cap-duotone" />
            <span>{{ t("degree") }}</span>
          </div>
          <div class="col-lg-6 col-md-6 d-flex align-items-center">
            <Icon class="iconify me-2" name="ph:cake-duotone" />
            <span>{{ INFO.birthday }} ({{ ageCalc(INFO.birthday) }} {{ t("years_old") }})</span>
          </div>
          <div class="col-lg-6 col-md-6 d-flex align-items-center">
            <Icon class="iconify me-2" name="ph:map-pin-duotone" />
            <span>{{ t("address") }}</span>
          </div>
          <div class="col-lg-6 col-md-6 d-flex align-items-center">
            <Icon class="iconify me-2" name="ph:envelope-simple-duotone" />
            <NuxtLink :to="`mailto:${INFO.email}`" class="text-break">{{ INFO.email }}</NuxtLink>
          </div>
          <div class="col-12 d-flex align-items-center flex-wrap gap-2">
            <NuxtLink
              v-for="socials of INFO.socials"
              :key="socials.name"
              :to="socials.url"
              :aria-label="socials.name"
              :title="socials.name"
              target="_blank"
              rel="noopener noreferrer"
              external
              class="socials-icons"
            >
              <Icon class="iconify me-2" :name="socials.icon" />
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
