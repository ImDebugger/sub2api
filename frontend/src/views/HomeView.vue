<template>
  <!-- Custom Home Content: Full Page Mode -->
  <div v-if="hasHomeContent" class="min-h-screen">
    <!-- iframe mode -->
    <iframe
      v-if="isHomeContentUrl"
      :src="homeContent.trim()"
      class="h-screen w-full border-0"
      allowfullscreen
    ></iframe>
    <!-- HTML mode - SECURITY: homeContent is admin-only setting, XSS risk is acceptable -->
    <div v-else v-html="homeContent"></div>
  </div>

  <!-- Compact Home Page -->
  <div
    v-else-if="compactHomeEnabled"
    data-testid="compact-home"
    class="flex min-h-screen flex-col bg-gray-50 text-gray-900 dark:bg-dark-950 dark:text-white"
  >
    <header class="border-b border-gray-200 px-4 py-4 sm:px-6 dark:border-dark-800">
      <nav class="mx-auto flex max-w-5xl flex-wrap items-center justify-between gap-3 sm:gap-4">
        <div class="flex min-w-0 flex-1 items-center gap-3">
          <img
            :src="siteLogo || '/logo.svg'"
            alt="Logo"
            class="h-9 w-9 shrink-0 rounded-lg object-contain"
          />
          <span class="min-w-0 truncate text-base font-semibold">{{ siteName }}</span>
        </div>
        <div class="flex max-w-full shrink-0 flex-wrap items-center justify-end gap-2">
          <LocaleSwitcher />
          <a
            v-if="docUrl"
            :href="docUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:text-dark-400 dark:hover:bg-dark-800"
            :title="t('home.viewDocs')"
          >
            <Icon name="book" size="md" />
          </a>
          <router-link
            v-if="showModelPlazaEntry"
            to="/model-plaza"
            class="flex h-10 shrink-0 items-center gap-1.5 rounded-lg px-2.5 text-sm font-medium text-gray-500 hover:bg-gray-100 hover:text-gray-700 dark:text-dark-400 dark:hover:bg-dark-800 dark:hover:text-white"
            :title="t('nav.modelPlaza')"
          >
            <Icon name="grid" size="md" />
            <span class="hidden sm:inline">{{ t('nav.modelPlaza') }}</span>
          </router-link>
          <button
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:text-dark-400 dark:hover:bg-dark-800"
            :title="isDark ? t('home.switchToLight') : t('home.switchToDark')"
            @click="toggleTheme"
          >
            <Icon v-if="isDark" name="sun" size="md" />
            <Icon v-else name="moon" size="md" />
          </button>
          <router-link
            :to="isAuthenticated ? dashboardPath : '/login'"
            class="inline-flex min-h-10 shrink-0 items-center justify-center rounded-lg bg-gray-900 px-4 py-2 text-sm font-medium text-white hover:bg-gray-800 dark:bg-white dark:text-gray-900 dark:hover:bg-gray-200"
          >
            {{ isAuthenticated ? t('home.dashboard') : t('home.login') }}
          </router-link>
          <router-link
            v-if="showRegister"
            to="/register"
            class="register-link min-h-10 px-4 font-medium"
          >
            {{ t('auth.signUp') }}
          </router-link>
        </div>
      </nav>
    </header>

    <main class="flex min-w-0 flex-1 items-center justify-center px-4 py-16 sm:px-6">
      <div class="min-w-0 max-w-2xl text-center">
        <img
          :src="siteLogo || '/logo.svg'"
          alt="Logo"
          class="mx-auto mb-6 h-20 w-20 rounded-2xl object-contain"
        />
        <h1 class="[overflow-wrap:anywhere] text-3xl font-bold md:text-4xl">{{ siteName }}</h1>
        <p class="mt-4 whitespace-pre-wrap [overflow-wrap:anywhere] text-base text-gray-600 dark:text-dark-300">{{ siteSubtitle }}</p>
        <div class="mt-8 flex flex-wrap justify-center gap-3">
          <router-link
            :to="isAuthenticated ? dashboardPath : '/login'"
            class="inline-flex min-h-10 items-center justify-center rounded-lg bg-primary-600 px-5 py-2.5 text-sm font-medium text-white hover:bg-primary-700"
          >
            {{ isAuthenticated ? t('home.goToDashboard') : t('home.login') }}
          </router-link>
          <router-link
            v-if="showRegister"
            to="/register"
            class="inline-flex min-h-10 items-center rounded-lg border border-primary-600 px-5 text-sm font-medium text-primary-700 hover:bg-primary-50 dark:text-primary-300 dark:hover:bg-dark-800"
          >
            {{ t('auth.signUp') }}
          </router-link>
        </div>
      </div>
    </main>

    <footer class="min-w-0 border-t border-gray-200 px-4 py-5 text-center text-sm text-gray-500 [overflow-wrap:anywhere] sm:px-6 dark:border-dark-800 dark:text-dark-400">
      &copy; {{ currentYear }} {{ siteName }}
    </footer>
  </div>

  <!-- Default Home Page -->
  <div v-else id="home" class="bg-white text-accent-900 dark:bg-dark-950 dark:text-white">
    <header class="relative z-20 border-b border-accent-900/5 dark:border-dark-800" @keydown.esc="menuOpen = false">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between gap-2 px-4 sm:px-8 lg:h-[72px]">
        <router-link to="/home" class="flex min-w-0 items-center gap-1.5 sm:gap-2.5" @click="menuOpen = false">
          <img :src="siteLogo || '/logo.svg'" class="h-9 w-9 shrink-0 rounded-xl object-contain" alt="" />
          <span class="truncate text-base font-bold tracking-tight max-[359px]:sr-only sm:text-2xl">{{ siteName }}</span>
        </router-link>

        <nav
          id="home-navigation"
          class="home-navigation"
          :class="menuOpen ? 'flex' : 'hidden'"
          @click="menuOpen = false"
        >
          <router-link to="/home" class="current-page" aria-current="page">{{ t('home.overview') }}</router-link>
          <button @click="featureSection?.scrollIntoView()">{{ t('home.capabilities') }}</button>
          <router-link v-if="showModelPlazaEntry" to="/model-plaza">{{ t('nav.modelPlaza') }}</router-link>
          <router-link to="/key-usage">{{ t('home.usage') }}</router-link>
        </nav>

        <div class="flex shrink-0 items-center gap-1 sm:gap-2">
          <LocaleSwitcher class="max-sm:[&>button>svg]:hidden sm:[&>button>span:first-child]:hidden" />
          <button
            class="rounded-lg p-2 text-accent-600 hover:bg-accent-100 dark:text-dark-300 dark:hover:bg-dark-800"
            :title="isDark ? t('home.switchToLight') : t('home.switchToDark')"
            @click="toggleTheme"
          >
            <Icon :name="isDark ? 'sun' : 'moon'" size="md" />
          </button>
          <span class="mx-2 hidden h-5 w-px bg-accent-200 sm:block dark:bg-dark-700"></span>
          <router-link
            :to="isAuthenticated ? dashboardPath : '/login'"
            class="inline-flex min-h-9 items-center gap-2 rounded-lg bg-accent-900 px-2 text-sm font-semibold text-white transition-colors hover:bg-accent-700 sm:px-5 dark:bg-white dark:text-dark-900 dark:hover:bg-dark-200"
          >
            <span v-if="isAuthenticated && userInitial" class="hidden text-primary-400 sm:inline dark:text-primary-700">{{ userInitial }}</span>
            {{ isAuthenticated ? t('home.dashboard') : t('home.login') }}
          </router-link>
          <router-link
            v-if="showRegister"
            to="/register"
            class="register-link min-h-9 px-2 font-semibold transition-colors sm:px-5"
          >
            {{ t('auth.signUp') }}
          </router-link>
          <button
            class="rounded-lg p-2 hover:bg-accent-100 lg:hidden dark:hover:bg-dark-800"
            :aria-expanded="menuOpen"
            aria-controls="home-navigation"
            :aria-label="t('home.menu')"
            @click="menuOpen = !menuOpen"
          >
            <Icon :name="menuOpen ? 'x' : 'menu'" />
          </button>
        </div>
      </div>
    </header>

    <main @click="menuOpen = false">
      <section class="hero relative isolate px-4 text-center">
        <img
          :src="isDark ? '/gateway-valley-night.png' : '/gateway-valley.png'"
          class="landscape absolute inset-x-0 bottom-0 -z-10 w-full"
          fetchpriority="high"
          alt=""
        />
        <div class="mx-auto max-w-5xl motion-safe:animate-slide-up">
          <p class="inline-flex max-w-full items-center gap-2 rounded-full border border-primary-600/20 bg-white/65 px-4 py-1.5 text-sm font-semibold tracking-wide text-primary-800 dark:border-primary-300/25 dark:bg-primary-400/10 dark:text-primary-200">
            <svg width="20" height="16" viewBox="0 0 13 10" fill="currentColor" shape-rendering="crispEdges" aria-hidden="true">
              <path fill-rule="evenodd" d="M2 0h1v1H2zm8 0h1v1h-1zM3 1h1v1H3zm6 0h1v1H9zM3 2h7v1h1v1h1v1h1v3h-1V6h-1v2H2V6H1v2H0V5h1V4h1V3h1zm0 2v2h2V4zm5 0v2h2V4zM2 8h2v1H2zm7 0h2v1H9z" />
            </svg>
            <span class="min-w-0 whitespace-pre-wrap [overflow-wrap:anywhere]">{{ siteSubtitle }}</span>
          </p>
          <h1 class="hero-title mt-6 font-extrabold">
            {{ t('home.headline') }}<span class="text-primary-600 dark:text-primary-300">{{ t('home.highlight') }}</span>
          </h1>
          <p class="mx-auto mt-5 max-w-2xl text-base leading-relaxed text-accent-600 [text-wrap:balance] sm:text-lg dark:text-dark-200">
            {{ t('home.heroDescription') }}
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-3 sm:gap-4">
            <router-link
              :to="isAuthenticated ? dashboardPath : '/login'"
              class="hero-action group border-primary-700/30 bg-primary-700 text-white shadow-lg shadow-primary-700/20 hover:bg-primary-800 dark:bg-primary-300 dark:text-primary-950 dark:hover:bg-primary-200"
            >
              {{ isAuthenticated ? t('home.goToDashboard') : t('home.getStarted') }}
              <Icon name="arrowRight" size="md" :stroke-width="2" class="motion-safe:transition-transform motion-safe:group-hover:translate-x-1" />
            </router-link>
            <a v-if="docUrl" :href="docUrl" target="_blank" rel="noopener noreferrer" class="hero-action secondary-action">
              <Icon name="book" size="md" :stroke-width="1.8" />
              {{ t('home.viewDocs') }}
            </a>
            <button v-else class="hero-action secondary-action" @click="exampleSection?.scrollIntoView()">
              <Icon name="terminal" size="md" :stroke-width="1.8" />
              {{ t('home.examples') }}
            </button>
          </div>
        </div>
      </section>

      <ul :aria-label="t('home.providers.title')" class="mx-auto grid max-w-6xl grid-cols-2 gap-x-4 gap-y-6 px-5 py-8 sm:grid-cols-3 lg:flex lg:justify-between lg:px-8 lg:py-10">
        <li v-for="provider in providers" :key="provider.id" class="flex items-center justify-center gap-2 text-lg font-semibold tracking-tight sm:text-2xl">
          <ProviderIcon :provider="provider.id" :size="32" class="h-6 w-6 shrink-0 sm:h-8 sm:w-8" :class="provider.color" />
          <span :class="provider.typeface">{{ provider.label }}</span>
        </li>
      </ul>

      <section ref="featureSection" class="border-y border-accent-200/70 bg-accent-50/70 dark:border-dark-800 dark:bg-dark-900/60" :aria-label="t('home.capabilities')">
        <div class="mx-auto grid max-w-6xl gap-5 px-5 py-10 sm:px-8 md:grid-cols-3 lg:py-14">
          <article v-for="(feature, index) in features" :key="feature" class="rounded-2xl border border-accent-200/80 bg-white p-6 shadow-sm lg:p-8 dark:border-dark-700 dark:bg-dark-900">
            <div class="feature-icon" :style="{ backgroundPositionX: `${index * 50}%` }" aria-hidden="true"></div>
            <h2 class="mb-2 mt-5 text-xl font-bold tracking-tight">{{ t(`home.features.${feature}`) }}</h2>
            <p class="leading-7 text-accent-600 dark:text-dark-300">{{ t(`home.features.${feature}Desc`) }}</p>
          </article>
        </div>
      </section>

      <section ref="exampleSection" class="mx-auto grid max-w-6xl items-center gap-8 px-5 py-14 sm:px-8 lg:grid-cols-[2fr_3fr] lg:gap-16 lg:py-20">
        <div>
          <h2 class="text-3xl font-bold tracking-tight">{{ t('home.examples') }}</h2>
          <p class="mt-4 leading-7 text-accent-600 dark:text-dark-300">{{ t('home.instructions') }}</p>
          <router-link :to="isAuthenticated ? '/keys' : '/login'" class="mt-5 inline-flex items-center gap-2 font-semibold text-primary-700 hover:underline dark:text-primary-300">
            {{ t('home.createKey') }} <Icon name="arrowRight" size="sm" :stroke-width="2" />
          </router-link>
        </div>
        <div class="terminal-container min-w-0 overflow-hidden rounded-2xl border border-dark-700 bg-dark-900 text-sm text-dark-100 shadow-card">
          <div class="flex flex-wrap items-center gap-x-5 border-b border-dark-700 px-4 sm:px-6">
            <button
              v-for="example in examples"
              :key="example"
              :aria-pressed="example === selectedExample"
              class="border-b-2 py-4 font-medium"
              :class="example === selectedExample ? 'border-primary-300 text-primary-300' : 'border-transparent text-dark-300 hover:text-white'"
              @click="selectedExample = example; copied = false"
            >
              {{ t(`home.${example}`) }}
            </button>
            <button class="ml-auto inline-flex items-center gap-1.5 py-3 text-dark-300 hover:text-white" :title="t('common.copy')" @click="copyToClipboard(command)">
              <Icon :name="copied ? 'check' : 'copy'" size="sm" />
              <span class="hidden sm:inline">{{ copied ? t('common.copied') : t('common.copy') }}</span>
            </button>
          </div>
          <pre class="overflow-x-auto p-4 leading-6 sm:p-6" tabindex="0"><code>{{ command }}</code></pre>
        </div>
      </section>
    </main>

    <footer class="border-t border-accent-200 dark:border-dark-800">
      <div class="mx-auto flex max-w-6xl flex-wrap items-center justify-between gap-4 px-5 py-7 text-sm text-accent-500 sm:px-8 dark:text-dark-400">
        <p class="[overflow-wrap:anywhere]">&copy; {{ currentYear }} {{ siteName }}. {{ t('home.footer.allRightsReserved') }}</p>
        <div class="flex gap-5">
          <a v-if="docUrl" :href="docUrl" target="_blank" rel="noopener noreferrer" class="hover:underline">{{ t('home.docs') }}</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { useAuthStore, useAppStore } from '@/stores'
import LocaleSwitcher from '@/components/common/LocaleSwitcher.vue'
import Icon from '@/components/icons/Icon.vue'
import ProviderIcon from '@/components/user/monitor/ProviderIcon.vue'
import { useClipboard } from '@/composables/useClipboard'
import { sanitizeUrl } from '@/utils/url'
import { FeatureFlags, isFeatureFlagEnabled } from '@/utils/featureFlags'

const { t } = useI18n()

const authStore = useAuthStore()
const appStore = useAppStore()

const menuOpen = ref(false)
const featureSection = ref<HTMLElement>()
const exampleSection = ref<HTMLElement>()

const providers = [
  { id: 'openai', label: 'OpenAI', color: '', typeface: 'font-bold' },
  { id: 'anthropic', label: 'Claude', color: 'text-[#d97757]', typeface: 'font-serif text-[1.14em]' },
  { id: 'gemini', label: 'Gemini', color: 'text-blue-500', typeface: 'font-medium' },
  { id: 'deepseek', label: 'DeepSeek', color: 'text-blue-600 dark:text-blue-400', typeface: '' },
  { id: 'grok', label: 'Grok', color: '', typeface: '' },
  { id: 'antigravity', label: 'Antigravity', color: 'text-indigo-500', typeface: 'font-medium' },
]
const features = ['unifiedGateway', 'multiAccount', 'balanceQuota']

const { copyToClipboard, copied } = useClipboard()
const examples = ['listModels', 'sendMessage'] as const
const selectedExample = ref<(typeof examples)[number]>('listModels')
const command = computed(() => {
  const configured = sanitizeUrl(appStore.cachedPublicSettings?.api_base_url || '')
  const url = new URL(configured || window.location.origin)
  // Keep the configured path prefix, but omit credentials, query and fragment from the shell example.
  const path = url.pathname.replace(/\/+$/, '').replace(/\/v1$/, '')
  const base = `${url.origin}${path}/v1`.replace(/'/g, '%27')
  const auth = '-H "Authorization: Bearer $API_KEY"'
  if (selectedExample.value === 'listModels') {
    return `curl '${base}/models' \\
  ${auth}`
  }
  return `curl '${base}/chat/completions' \\
  ${auth} \\
  -H 'Content-Type: application/json' \\
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'`
})

// Site settings - directly from appStore (already initialized from injected config)
const siteName = computed(() => appStore.cachedPublicSettings?.site_name || appStore.siteName || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.cachedPublicSettings?.site_logo || appStore.siteLogo || '', { allowRelative: true, allowDataUrl: true }))
const siteSubtitle = computed(() => appStore.cachedPublicSettings?.site_subtitle || 'AI API Gateway Platform')
const docUrl = computed(() => sanitizeUrl(appStore.cachedPublicSettings?.doc_url || appStore.docUrl || ''))
const homeContent = computed(() => appStore.cachedPublicSettings?.home_content || '')
const hasHomeContent = computed(() => homeContent.value.trim().length > 0)
const compactHomeEnabled = computed(() => appStore.cachedPublicSettings?.compact_home_enabled === true)
const modelPlazaEnabled = computed(() => isFeatureFlagEnabled(FeatureFlags.modelPlaza))

// Check if homeContent is a URL (for iframe display)
const isHomeContentUrl = computed(() => {
  const content = homeContent.value.trim()
  return content.startsWith('http://') || content.startsWith('https://')
})

// Theme
const isDark = ref(document.documentElement.classList.contains('dark'))

// Auth state
const isAuthenticated = computed(() => authStore.isAuthenticated)
const showRegister = computed(() =>
  !isAuthenticated.value && !appStore.backendModeEnabled && appStore.cachedPublicSettings?.registration_enabled === true,
)
const modelPlazaRequiresAuth = computed(
  () => appStore.cachedPublicSettings?.model_plaza_require_auth === true,
)
const showModelPlazaEntry = computed(
  () => modelPlazaEnabled.value && (isAuthenticated.value || !modelPlazaRequiresAuth.value),
)
const isAdmin = computed(() => authStore.isAdmin)
const dashboardPath = computed(() => isAdmin.value ? '/admin/dashboard' : '/dashboard')
const userInitial = computed(() => {
  const user = authStore.user
  if (!user || !user.email) return ''
  return user.email.charAt(0).toUpperCase()
})

// Current year for footer
const currentYear = computed(() => new Date().getFullYear())

// Toggle theme
function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

// Initialize theme
function initTheme() {
  const savedTheme = localStorage.getItem('theme')
  if (
    savedTheme === 'dark' ||
    (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)
  ) {
    isDark.value = true
    document.documentElement.classList.add('dark')
  }
}

onMounted(() => {
  initTheme()

  // Check auth state
  authStore.checkAuth()

  // Ensure public settings are loaded (will use cache if already loaded from injected config)
  if (!appStore.publicSettingsLoaded) {
    appStore.fetchPublicSettings()
  }
})
</script>

<style scoped>
.register-link {
  @apply inline-flex items-center rounded-lg bg-primary-700 text-sm text-white hover:bg-primary-800;
  @apply dark:bg-primary-300 dark:text-dark-950 dark:hover:bg-primary-200;
}

.home-navigation {
  @apply absolute inset-x-0 top-full flex-col gap-1 border-b bg-white p-4 text-sm font-medium text-accent-600 shadow-lg dark:bg-dark-950 dark:text-dark-300;
  @apply lg:static lg:flex lg:shrink-0 lg:flex-row lg:items-center lg:gap-7 lg:border-none lg:p-0 lg:shadow-none xl:gap-9;
}

.home-navigation > a,
.home-navigation > button {
  @apply rounded-lg px-3 py-3 text-left hover:text-primary-700 lg:px-0 dark:hover:text-primary-300;
}

.home-navigation .current-page {
  @apply relative font-semibold text-primary-700 dark:text-primary-300;
}

.home-navigation .current-page::after {
  @apply absolute inset-x-1 -bottom-0.5 hidden h-0.5 rounded-full bg-primary-500 content-[''] lg:block;
}

.hero {
  @apply bg-primary-50 dark:bg-dark-900;
  padding-top: clamp(4.25rem, 5.8vw, 6.5rem);
  padding-bottom: clamp(13.75rem, 16.5vw, 20rem);
}

.landscape {
  height: 100%;
  image-rendering: pixelated;
}

.hero-title {
  font-size: clamp(2.5rem, 4.75vw, 4.75rem);
  line-height: 1.18;
}

.hero-title:lang(en) {
  font-size: clamp(2.5rem, 5.35vw, 5.35rem);
  letter-spacing: -0.055em;
}

.hero-action {
  @apply inline-flex min-h-12 items-center justify-center gap-2.5 rounded-xl border px-6 font-semibold transition-colors sm:min-h-[52px] sm:px-8;
}

.secondary-action {
  @apply border-accent-900/15 bg-white text-accent-800 shadow-sm hover:bg-accent-50 dark:border-white/25 dark:bg-dark-800 dark:text-white dark:hover:bg-dark-700;
}

.feature-icon {
  width: 56px;
  height: 56px;
  background: url('/gateway-features.png') no-repeat 0 50% / 300% 100%;
  image-rendering: pixelated;
}

@media (max-width: 900px) {
  .hero {
    padding-top: 3rem;
    padding-bottom: 11rem;
    @apply bg-gradient-to-b from-primary-100 via-primary-50 to-primary-50 dark:from-dark-950 dark:via-dark-900 dark:to-dark-900;
  }

  .landscape {
    height: 21rem;
    mask-image: linear-gradient(transparent, black 45%);
  }
}

@media (max-width: 639px) {
  .hero-title span {
    display: block;
  }

  .hero-title {
    font-size: clamp(2.1rem, 9vw, 2.8rem);
  }

  .hero {
    padding-bottom: 11rem;
  }

  .landscape {
    height: 14rem;
    mask-image: linear-gradient(transparent, black 33%);
  }

  .hero-action {
    @apply gap-1.5 px-3 text-sm;
  }
}
</style>
