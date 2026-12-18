<script setup>
const lang = useState("lang");
</script>

<template>
  <div id="work-experience">
    <div data-aos="fade-right">
      <h2 class="h3 fw-bold mb-4">{{ t("work_experience") }}</h2>
      <div v-for="(work, index) of WORK_EXPERIENCE" :key="index" class="mb-3 bg-card p-3 p-lg-4 rounded-1 shadow-sm border">
        <div class="h5 mb-0 d-flex align-items-center gap-2 flex-wrap">
          <span class="text-primary fw-bold">{{ work.position[lang] }}</span>
          <span>{{ t("at") }}</span>
          <span class="text-primary fw-bold">{{ work.company.name }}</span>
          <NuxtLink v-if="work.company.url" :to="work.company.url" target="_blank" external rel="noopener noreferrer" :aria-label="`${work.company.name} website`">
            <Icon name="twemoji:globe-with-meridians" />
          </NuxtLink>
          <NuxtLink v-if="work.company.linkedin" :to="work.company.linkedin" target="_blank" external rel="noopener noreferrer" :aria-label="`${work.company.name} LinkedIn`">
            <Icon name="logos:linkedin-icon" />
          </NuxtLink>
        </div>
        <p class="m-0">{{ work.location[lang] }}</p>
        <p class="m-0 text-muted">{{ getMonth(work.start_month) }} {{ work.start_year }} — {{ getMonth(work.end_month) }} {{ work.end_year }}</p>
        <ul class="mt-3 mb-0">
          <li v-for="(desc, index2) of work.description[lang]" :key="index2" class="mb-1">
            <span v-html="desc" />
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
