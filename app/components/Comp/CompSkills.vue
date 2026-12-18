<template>
  <div id="skills">
    <h2 class="h3 fw-bold mb-4" data-aos="fade-right">{{ t("main_skills") }}</h2>
    <div class="table-responsive">
      <table class="table table-borderless m-0 align-middle">
        <tbody>
          <tr v-for="(main_skills, index) of SKILLS" :key="index">
            <td class="col-3 text-center bg-primary rounded-1" data-aos="fade-right">
              <span class="fw-bold text-color-inverted">{{ t(main_skills.skill_id) }}</span>
            </td>
            <td>
              <span v-for="(skills, index2) of main_skills.skills" :key="index2" class="d-inline-flex align-items-center shadow-sm m-1 px-2 py-2 rounded-1 bg-card" data-aos="zoom-in">
                <Icon class="iconify me-1" :name="skills.icon" size="1.2em" :style="{ width: '1em', color: skills?.color }" />
                {{ skills.name }}
              </span>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
