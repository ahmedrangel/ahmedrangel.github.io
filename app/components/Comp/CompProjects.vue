<script setup>
import { MasonryWall } from "@yeger/vue-masonry-wall";

const projectsOrdered = computed(() => {
  return sortProjects(PROJECTS);
});

const lang = useState("lang");
</script>

<template>
  <div id="projects">
    <h2 class="h3 fw-bold mb-4" data-aos="fade-right">{{ t("projects") }}</h2>
    <MasonryWall :items="projectsOrdered" :ssr-columns="1" :gap="16" :max-columns="2" :column-width="400" data-aos="fade-in">
      <template #default="{ item: projects }">
        <div :id="projects.id" class="card overflow-hidden bg-card shadow-sm border rounded-1">
          <div v-if="projects?.images?.length === 1" class="ratio ratio-16x9 border-bottom">
            <img :src="`/images/${projects.images[0]}`" :alt="projects.name" class="w-100 h-100 object-fit-cover" loading="lazy" decoding="async">
          </div>
          <div v-else-if="projects?.images?.length > 1" class="carousel slide carousel-fade border-bottom" data-bs-ride="carousel">
            <div class="carousel-indicators mb-2">
              <div class="px-2 rounded-1 d-flex bg-indicator">
                <button v-for="(image, i) of projects.images" :key="i" type="button" class="btn-indicator" :data-bs-target="`#${projects.id} .carousel`" :data-bs-slide-to="i" :class="{ active: !i }" aria-current="true" :aria-label="`${projects.title} ${i + 1}`" />
              </div>
            </div>
            <div class="carousel-inner ratio ratio-16x9">
              <div v-for="(image, i) of projects.images" :key="i" class="carousel-item h-100" :class="{ active: !i }" data-bs-interval="7000">
                <img :src="`/images/${image}`" :alt="`${projects.name} ${i + 1}`" class="d-block w-100 h-100 object-fit-cover" loading="lazy" decoding="async">
              </div>
            </div>
          </div>
          <div class="card-body">
            <div class="d-flex align-items-center mb-2 gap-2" data-aos="fade-right">
              <span v-if="projects.type" :title="projectTypes.find(el => el.value === projects.type).title" class="d-flex">
                <Icon class="h5 m-0" :name="projectTypes.find(el => el.value === projects.type).icon" height="22" />
              </span>
              <NuxtLink :to="projects.url || projects.repository" target="_blank" class="text-primary fw-bold d-inline-block">
                <h3 class="h5 m-0 fw-bold">
                  {{ projects.name }}
                </h3>
              </NuxtLink>
            </div>
            <p class="small text-body-secondary mb-2">{{ getMonth(projects.start_month) }} {{ projects.start_year }} — {{ getMonth(projects.end_month) }} {{ projects.end_year }}</p>
            <div class="my-2" data-aos="fade-left">
              <p v-html="lang === 'en' ? projects.desc_en : projects.desc_es" />
              <ul v-if="projects?.desc_li_en?.length || projects?.desc_li_es?.length">
                <li v-for="(li, index2) of lang === 'en' ? projects.desc_li_en : projects.desc_li_es" :key="index2">
                  <span v-html="li" />
                </li>
              </ul>
            </div>
            <div class="d-flex gap-2 flex-wrap" data-aos="fade-right">
              <small v-for="(tags, index3) of projects.tags" :key="index3" class="border px-2 py-1 text-nowrap rounded-1 small">
                {{ tags }}
              </small>
            </div>
          </div>
          <div class="card-footer p-0 d-flex gap-1 border-0">
            <NuxtLink v-if="projects.repository" class="rounded-0 bg-secondary w-100 fw-bold text-white d-flex gap-1 justify-content-center align-items-center border-0 border-bottom border-top h6 m-0 py-2" target="_blank" :to="projects.repository">
              <Icon name="simple-icons:github" size="1.2em" />
              {{ t("repository") }}
            </NuxtLink>
            <NuxtLink v-if="projects.url" class="rounded-0 bg-primary w-100 fw-bold text-color-inverted d-flex gap-1 justify-content-center align-items-center border-0 border-bottom border-top h6 m-0 py-2" target="_blank" :to="projects.url">
              <Icon name="ic:round-launch" size="1.2em" />
              <span>{{ t("view") }}</span>
            </NuxtLink>
          </div>
        </div>
      </template>
    </MasonryWall>
  </div>
</template>
