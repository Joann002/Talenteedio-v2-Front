<template>
  <div class="page-wrapper">
    <div class="entreprises-page">
      <PublicNav />
      <PublicPageHeader
        :eyebrow="t('entreprises.hero.label')"
        :title="t('entreprises.hero.title')"
        :description="t('entreprises.hero.description')"
        image="/images/Gemini_Generated_Image_qnpq2xqnpq2xqnpq.webp"
      >
        <template #meta>
          <strong>{{ loading ? '—' : entreprises.length }}</strong>
          <span>{{ t(entreprises.length === 1 ? 'entreprises.results.company' : 'entreprises.results.companies') }}</span>
        </template>
      </PublicPageHeader>

      <section class="company-tools" :aria-label="t('common.search')">
        <div class="company-container">
          <form class="company-search" role="search" @submit.prevent="showResults">
            <label class="company-search-field">
              <span class="company-field-label">{{ t('entreprises.search.placeholder') }}</span>
              <span class="company-input-wrap">
                <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
                <input v-model="search" type="search" :placeholder="t('entreprises.search.placeholder')" />
              </span>
            </label>
            <button type="submit" class="company-search-button">{{ t('common.search') }}<i class="fa-solid fa-arrow-right" aria-hidden="true"></i></button>
          </form>
          <div v-if="sectors.length" class="company-sectors">
            <span id="company-sector-label" class="company-field-label">{{ t('entreprises.detail.sector') }}</span>
            <div class="company-sector-list" role="group" aria-labelledby="company-sector-label">
              <button type="button" class="company-sector" :class="{ 'company-sector--active': activeSector === null }" :aria-pressed="activeSector === null" @click="activeSector = null">{{ t('entreprises.filters.all') }}</button>
              <button v-for="sector in sectors" :key="sector.id" type="button" class="company-sector" :class="{ 'company-sector--active': activeSector === sector.id }" :aria-pressed="activeSector === sector.id" :title="sector.name" @click="activeSector = sector.id">{{ sector.name }}</button>
            </div>
          </div>
        </div>
      </section>

      <section id="company-results" ref="resultsRef" class="ent-body" :aria-busy="loading">
        <div class="company-container">
          <div class="company-results-header">
            <p class="company-results-count" role="status">
              <template v-if="loading">{{ t('common.loading') }}</template>
              <template v-else><strong>{{ filtered.length }}</strong> {{ t(filtered.length === 1 ? 'entreprises.results.company' : 'entreprises.results.companies') }}</template>
            </p>
            <button v-if="hasFilters" type="button" class="company-reset" @click="resetFilters"><i class="fa-solid fa-rotate-left" aria-hidden="true"></i>{{ t('common.reset') }}</button>
          </div>

          <div v-if="hasFilters" class="company-active-filters">
            <button v-if="search.trim()" type="button" class="company-filter" :aria-label="`${t('common.actions.clear')} : ${search}`" @click="search = ''">{{ search }}<i class="fa-solid fa-xmark" aria-hidden="true"></i></button>
            <button v-if="activeSector !== null" type="button" class="company-filter" :aria-label="`${t('common.actions.clear')} : ${selectedSector}`" @click="activeSector = null">{{ selectedSector }}<i class="fa-solid fa-xmark" aria-hidden="true"></i></button>
          </div>

          <div v-if="loading" class="ent-grid" aria-hidden="true">
            <div v-for="n in 6" :key="n" class="ent-card company-skeleton">
              <div class="company-sk-logo"></div><div class="company-sk-line"></div><div class="company-sk-line"></div><div class="company-sk-line company-sk-line--short"></div>
            </div>
          </div>

          <div v-else-if="filtered.length" class="ent-grid">
            <router-link v-for="company in filtered" :key="company.id" :to="`/entreprises/${company.id}`" class="ent-card ent-card--link">
              <div class="company-card-head">
                <div class="company-logo">
                  <img v-if="company.logo_url && !failedLogos.has(company.id)" :src="company.logo_url" loading="lazy" :alt="company.nom" width="64" height="64" @error="failedLogos.add(company.id)" />
                  <span v-else>{{ company.nom?.charAt(0).toUpperCase() || 'T' }}</span>
                </div>
                <span v-if="company.activity_sector?.name" class="company-sector-badge" :title="company.activity_sector.name">{{ company.activity_sector.name }}</span>
              </div>
              <div class="company-identity">
                <h3 class="ent-name" :title="company.nom">{{ company.nom }}</h3>
                <p v-if="company.ville || company.pays" class="company-location"><i class="fa-solid fa-location-dot" aria-hidden="true"></i>{{ [company.ville, company.pays].filter(Boolean).join(', ') }}</p>
              </div>
              <p v-if="company.description" class="company-description">{{ stripHtml(company.description) }}</p>
              <div class="company-stats">
                <div><strong>{{ company.offres_count ?? 0 }}</strong><span>{{ t(company.offres_count === 1 ? 'entreprises.card.offer' : 'entreprises.card.offers') }}</span></div>
                <div><strong>{{ company.evenements_count ?? 0 }}</strong><span>{{ t(company.evenements_count === 1 ? 'entreprises.card.event' : 'entreprises.card.events') }}</span></div>
                <div><strong>{{ company.articles_count ?? 0 }}</strong><span>{{ t(company.articles_count === 1 ? 'entreprises.detail.article' : 'entreprises.detail.articles') }}</span></div>
              </div>
              <span class="company-card-action">{{ t('entreprises.card.viewCompany') }}<i class="fa-solid fa-arrow-right" aria-hidden="true"></i></span>
            </router-link>
          </div>

          <div v-else class="company-empty">
            <span class="company-empty-icon"><i class="fa-solid fa-building" aria-hidden="true"></i></span>
            <p>{{ t('entreprises.empty') }}</p>
            <button type="button" class="company-search-button" @click="resetFilters">{{ t('common.reset') }}</button>
          </div>
        </div>
      </section>
    </div>
    <Footer />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import axios from 'axios'
import PublicNav from './PublicNav.vue'
import Footer from './Footer.vue'
import PublicPageHeader from './shared/PublicPageHeader.vue'

const { t } = useI18n()
const apiBase = import.meta.env.VITE_API_URL || 'http://localhost:8000'
const entreprises = ref([])
const sectors = ref([])
const loading = ref(true)
const search = ref('')
const activeSector = ref(null)
const resultsRef = ref(null)
const failedLogos = ref(new Set())
const hasFilters = computed(() => Boolean(search.value.trim() || activeSector.value !== null))
const selectedSector = computed(() => sectors.value.find(sector => sector.id === activeSector.value)?.name || '')

const filtered = computed(() => {
  const query = search.value.trim().toLocaleLowerCase()
  return entreprises.value.filter(company => {
    const matchesSearch = !query || [company.nom, company.activity_sector?.name, company.ville, company.pays]
      .some(value => value?.toLocaleLowerCase().includes(query))
    return matchesSearch && (activeSector.value === null || company.activity_sector?.id === activeSector.value)
  })
})

const stripHtml = value => value.replace(/<[^>]*>/g, ' ').replace(/\s+/g, ' ').trim()
const resetFilters = () => { search.value = ''; activeSector.value = null }
const showResults = () => resultsRef.value?.scrollIntoView({
  behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth',
  block: 'start',
})

onMounted(async () => {
  try {
    const [companiesResponse, referentialsResponse] = await Promise.all([
      axios.get(`${apiBase}/public/entreprises`),
      axios.get(`${apiBase}/public/referentiels`),
    ])
    entreprises.value = companiesResponse.data
    sectors.value = referentialsResponse.data.activity_sectors || []
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.entreprises-page {
  --company-navy: #040a5d;
  --company-blue: #192bc2;
  --company-orange: #f07c00;
  --company-border: #e1e6f1;
  --company-muted: #626d83;
  min-height: 100vh;
  background: #f6f7fb;
  color: var(--company-navy);
  font-family: 'Open Sans', sans-serif;
}
.company-container { width: 100%; max-width: 1200px; margin: 0 auto; padding: 0 24px; }
button, input { font: inherit; }
button { cursor: pointer; }
a:focus-visible, button:focus-visible { outline: 3px solid var(--company-orange); outline-offset: 4px; }
.company-tools { background: #fff; border-bottom: 1px solid var(--company-border); }
.company-tools > .company-container { padding-top: 28px; padding-bottom: 28px; }
.company-search { display: grid; grid-template-columns: minmax(0, 1fr) auto; align-items: end; gap: 16px; margin: 0; }
.company-search-field { display: flex; flex-direction: column; gap: 10px; min-width: 0; }
.company-field-label { display: block; color: #48536d; font-size: 11px; font-weight: 700; letter-spacing: .7px; text-transform: uppercase; }
.company-input-wrap { display: flex; align-items: center; gap: 12px; height: 48px; padding: 0 16px; border: 1px solid var(--company-border); border-radius: 8px; background: #f8f9fc; }
.company-input-wrap > i { color: #78829b; font-size: 15px; }
.company-input-wrap:focus-within { border-color: var(--company-blue); box-shadow: 0 0 0 3px rgba(25,43,194,.1); }
.company-input-wrap input { width: 100%; min-width: 0; height: 100%; border: none; outline: none; background: transparent; color: var(--company-navy); font-size: 16px; }
.company-input-wrap input::placeholder { color: #737d94; }
.company-search-button { display: inline-flex; align-items: center; justify-content: center; gap: 20px; min-height: 48px; padding: 12px 24px; border: none; border-radius: 8px; background: var(--company-orange); color: var(--company-navy); font-size: 13px; font-weight: 700; transition: background .2s; }
.company-search-button:hover { background: #ffac4b; }
.company-sectors { display: flex; align-items: flex-start; gap: 24px; margin-top: 24px; padding-top: 22px; border-top: 1px solid #edf0f6; }
.company-sectors > .company-field-label { flex-shrink: 0; padding-top: 14px; }
.company-sector-list { display: flex; flex-wrap: wrap; gap: 8px; min-width: 0; }
.company-sector { max-width: 250px; min-height: 44px; padding: 9px 16px; border: 1px solid var(--company-border); border-radius: 7px; background: #fff; color: #58627b; font-size: 12px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; transition: background .2s, color .2s, border-color .2s; }
.company-sector:hover { border-color: #b8c1ec; color: var(--company-blue); }
.company-sector--active, .company-sector--active:hover { background: var(--company-blue); border-color: var(--company-blue); color: #fff; }
.ent-body { padding: 36px 0 72px; scroll-margin-top: calc(var(--site-bar-h, 72px) + 24px); }
.company-results-header { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 24px; }
.company-results-count { margin: 0; color: var(--company-muted); font-size: 14px; }
.company-results-count strong { color: var(--company-navy); font-size: 24px; font-weight: 700; font-variant-numeric: tabular-nums; }
.company-reset { display: inline-flex; align-items: center; gap: 8px; min-height: 44px; padding: 10px 14px; border: 1px solid var(--company-border); border-radius: 8px; background: #fff; color: #58627b; font-size: 12px; }
.company-reset:hover { color: var(--company-blue); border-color: #b8c1ec; }
.company-active-filters { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 24px; }
.company-filter { display: inline-flex; align-items: center; gap: 12px; max-width: 100%; min-height: 44px; padding: 8px 12px; border: 1px solid #dce1f8; border-radius: 7px; background: #edf0ff; color: var(--company-blue); font-size: 12px; overflow-wrap: anywhere; }
.company-filter i { flex-shrink: 0; }
.ent-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 24px; }
.ent-card { display: flex; flex-direction: column; gap: 20px; min-width: 0; min-height: 360px; padding: 26px; border: 1px solid var(--company-border); border-radius: 14px; background: #fff; color: inherit; text-decoration: none; transition: border-color .2s, background .2s; }
.ent-card:hover { border-color: #9eaade; background: #fdfdff; }
.company-card-head { display: flex; align-items: center; justify-content: space-between; gap: 16px; min-width: 0; }
.company-logo { display: grid; place-items: center; flex: 0 0 64px; height: 64px; overflow: hidden; border: 1px solid #e8ecf5; border-radius: 14px; background: #f5f6fc; color: var(--company-blue); font-size: 27px; font-weight: 700; }
.company-logo img { display: block; width: 100%; height: 100%; padding: 8px; object-fit: contain; }
.company-sector-badge { max-width: 60%; min-width: 0; padding: 6px 9px; border-radius: 5px; background: #eef0ff; color: #3445a9; font-size: 10px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.company-identity { min-width: 0; }
.ent-name { margin: 0 0 10px; color: var(--company-navy); font-size: 22px; font-weight: 700; line-height: 1.35; letter-spacing: -.4px; text-transform: none; }
.company-location { display: flex; align-items: flex-start; gap: 7px; margin: 0; color: var(--company-muted); font-size: 12px; line-height: 1.6; overflow-wrap: anywhere; }
.company-location i { margin-top: 3px; }
.company-description { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; line-clamp: 3; overflow: hidden; margin: 0; color: var(--company-muted); font-size: 14px; line-height: 1.75; overflow-wrap: anywhere; }
.company-stats { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; margin-top: auto; padding-top: 20px; border-top: 1px solid #edf0f6; }
.company-stats > div { display: flex; flex-direction: column; gap: 3px; min-width: 0; }
.company-stats strong { color: var(--company-navy); font-size: 20px; font-weight: 700; line-height: 1.3; }
.company-stats span { color: var(--company-muted); font-size: 12px; overflow-wrap: anywhere; }
.company-card-action { display: flex; align-items: center; justify-content: space-between; gap: 12px; color: var(--company-blue); font-size: 12px; font-weight: 700; }
.company-card-action i { display: grid; place-items: center; width: 32px; height: 32px; border-radius: 50%; background: #edf0ff; transition: background .2s, color .2s; }
.ent-card:hover .company-card-action i { background: var(--company-blue); color: #fff; }
.company-skeleton { min-height: 360px; pointer-events: none; }
.company-sk-logo, .company-sk-line { border-radius: 6px; background: #ebedf5; animation: shimmer 1.4s ease-in-out infinite; }
.company-sk-logo { width: 64px; height: 64px; border-radius: 14px; }
.company-sk-line { width: 100%; height: 16px; }
.company-sk-line--short { width: 60%; }
.company-empty { display: flex; flex-direction: column; align-items: center; gap: 20px; padding: 56px 24px; border: 1px dashed #cfd6ea; border-radius: 14px; background: #fff; text-align: center; }
.company-empty-icon { display: grid; place-items: center; width: 64px; height: 64px; border-radius: 18px; background: #edf0ff; color: var(--company-blue); font-size: 24px; }
.company-empty p { margin: 0; color: var(--company-muted); font-size: 16px; }
@keyframes shimmer { 50% { opacity: .45; } }
@media (max-width: 1050px) { .ent-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 700px) {
  .company-container { padding-right: 20px; padding-left: 20px; }
  .company-tools > .company-container { padding-top: 24px; padding-bottom: 24px; }
  .company-search { grid-template-columns: minmax(0, 1fr); }
  .company-sectors { flex-direction: column; gap: 12px; }
  .company-sectors > .company-field-label { padding-top: 0; }
  .company-sector { max-width: 100%; }
  .ent-grid { grid-template-columns: minmax(0, 1fr); gap: 16px; }
  .ent-card { padding: 24px; }
}
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } }
</style>
