<script setup>
import SectionWrapper from "../components/SectionWrapper.vue";
import AccordionCard from "../components/AccordionCard.vue";
import TagBadge from "../components/TagBadge.vue";
import { experience } from "../data/experience.js";

// "2024-02-07" -> [y, m, d]; missing end means today
const parts = (date) => {
  if (!date) {
    const now = new Date();
    return [now.getFullYear(), now.getMonth() + 1, now.getDate()];
  }
  return date.split("-").map(Number);
};

// Completed months between start and end
const monthsIn = (job) => {
  const [y1, m1, d1] = parts(job.start);
  const [y2, m2, d2] = parts(job.end);
  return (y2 - y1) * 12 + (m2 - m1) - (d2 < d1 ? 1 : 0);
};

const formatMonths = (total) => {
  const y = Math.floor(total / 12);
  const m = total % 12;
  return [y && `${y} yr${y > 1 ? "s" : ""}`, m && `${m} mo${m > 1 ? "s" : ""}`].filter(Boolean).join(" ") || "< 1 mo";
};

const totalExperience = formatMonths(experience.reduce((sum, job) => sum + monthsIn(job), 0));
</script>

<template>
  <SectionWrapper id="experience" title="Experience">
    <p class="exp-total">{{ totalExperience }} of total experience</p>

    <div class="experience-list">
      <AccordionCard
        v-for="(job, index) in experience"
        :key="index"
        :title="job.role"
        :subtitle="`${job.company} · ${job.duration} · ${formatMonths(monthsIn(job))}`"
        :teaser="job.bullets ? job.bullets.slice(0, 2) : []"
      >
        <p class="exp-description">{{ job.description }}</p>

        <ul v-if="job.bullets && job.bullets.length" class="exp-bullets">
          <li v-for="(item, i) in job.bullets" :key="i">{{ item }}</li>
        </ul>

        <div class="exp-tech">
          <TagBadge v-for="tech in job.technologies" :key="tech" :label="tech" />
        </div>
      </AccordionCard>
    </div>
  </SectionWrapper>
</template>

<style scoped>
.exp-total {
  color: var(--color-text-secondary);
  font-size: 0.9rem;
  margin: -0.5rem 0 1.25rem;
}

.experience-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.exp-description {
  color: var(--color-text-secondary);
  margin-bottom: 1rem;
  line-height: 1.6;
  font-size: 0.9rem;
}

.exp-bullets {
  padding-left: 1.25rem;
  margin: 0 0 1rem;
}

.exp-bullets li {
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  margin-bottom: 0.4rem;
  line-height: 1.55;
}

.exp-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-top: 0.25rem;
}
</style>
