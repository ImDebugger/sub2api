<template>
  <div v-if="pixel" class="pixel-scene relative isolate flex min-h-screen flex-col text-accent-900 dark:text-white">
    <img
      :src="isDark ? '/gateway-valley-night.png' : '/gateway-valley.png'"
      alt=""
      class="pixel-landscape pointer-events-none absolute inset-x-0 bottom-0 -z-10 w-full select-none object-cover sm:object-fill"
    />
    <header class="relative z-10 flex items-center justify-between gap-3 px-5 py-4 sm:px-10 sm:py-6">
      <router-link to="/home" :title="t('home.overview')" class="flex min-w-0 items-center gap-2.5">
        <img :src="siteLogo || '/logo.svg'" alt="" class="h-9 w-9 shrink-0 rounded-xl object-contain" />
        <span class="truncate text-xl font-bold tracking-tight sm:text-2xl">{{ siteName }}</span>
      </router-link>
      <div class="flex shrink-0 items-center gap-2 rounded-lg border border-white/70 bg-white/70 px-1.5 py-1 dark:border-dark-700 dark:bg-dark-900/80">
        <LocaleSwitcher class="sm:[&>button>span:first-child]:hidden" />
        <span class="h-4 w-px bg-accent-300 dark:bg-dark-600"></span>
        <button
          type="button"
          class="rounded-md p-2 text-accent-700 hover:bg-primary-100 dark:text-dark-200 dark:hover:bg-dark-700"
          :title="isDark ? t('home.switchToLight') : t('home.switchToDark')"
          @click="toggleTheme"
        >
          <Icon :name="isDark ? 'sun' : 'moon'" size="md" />
        </button>
      </div>
    </header>

    <main class="flex flex-1 items-center justify-center px-5 pb-24 pt-7 sm:px-8 sm:pb-20">
      <div class="pixel-panel min-w-0 w-full max-w-[424px] px-5 py-7 sm:px-9 sm:py-8">
        <slot />
        <div v-if="$slots.footer" class="mt-5 border-t border-dashed border-accent-200 pt-4 text-center text-sm dark:border-dark-700">
          <slot name="footer" />
        </div>
      </div>
    </main>

    <footer class="truncate px-5 py-4 text-xs text-white sm:px-10 sm:py-6">
      &copy; {{ currentYear }} {{ siteName }}
    </footer>
  </div>

  <div v-else class="relative flex min-h-screen items-center justify-center overflow-hidden p-4">
    <!-- Background -->
    <div
      class="absolute inset-0 bg-gradient-to-br from-gray-50 via-primary-50/30 to-gray-100 dark:from-dark-950 dark:via-dark-900 dark:to-dark-950"
    ></div>

    <!-- Decorative Elements -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden">
      <!-- Gradient Orbs -->
      <div
        class="absolute -right-40 -top-40 h-80 w-80 rounded-full bg-primary-400/20 blur-3xl"
      ></div>
      <div
        class="absolute -bottom-40 -left-40 h-80 w-80 rounded-full bg-primary-500/15 blur-3xl"
      ></div>
      <div
        class="absolute left-1/2 top-1/2 h-96 w-96 -translate-x-1/2 -translate-y-1/2 rounded-full bg-primary-300/10 blur-3xl"
      ></div>

      <!-- Grid Pattern -->
      <div
        class="absolute inset-0 bg-[linear-gradient(rgba(20,184,166,0.03)_1px,transparent_1px),linear-gradient(90deg,rgba(20,184,166,0.03)_1px,transparent_1px)] bg-[size:64px_64px]"
      ></div>
    </div>

    <!-- Content Container -->
    <div class="relative z-10 w-full max-w-md">
      <!-- Logo/Brand -->
      <div class="mb-8 text-center">
        <!-- Custom Logo or Default Logo -->
        <template v-if="settingsLoaded">
          <div
            class="mb-4 inline-flex h-16 w-16 items-center justify-center overflow-hidden rounded-2xl shadow-lg shadow-primary-500/30"
          >
            <img :src="siteLogo || '/logo.svg'" alt="Logo" class="h-full w-full object-contain" />
          </div>
          <h1 class="text-gradient mb-2 text-3xl font-bold">
            {{ siteName }}
          </h1>
          <p class="text-sm text-gray-500 dark:text-dark-400">
            {{ siteSubtitle }}
          </p>
        </template>
      </div>

      <!-- Card Container -->
      <div class="card-glass rounded-2xl p-8 shadow-glass">
        <slot />
      </div>

      <!-- Footer Links -->
      <div class="mt-6 text-center text-sm">
        <slot name="footer" />
      </div>

      <!-- Copyright -->
      <div class="mt-8 text-center text-xs text-gray-400 dark:text-dark-500">
        &copy; {{ currentYear }} {{ siteName }}. All rights reserved.
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import LocaleSwitcher from '@/components/common/LocaleSwitcher.vue'
import Icon from '@/components/icons/Icon.vue'
import { useAppStore } from '@/stores'
import { sanitizeUrl } from '@/utils/url'

defineProps<{ pixel?: boolean }>()

const { t } = useI18n()
const appStore = useAppStore()
const isDark = ref(document.documentElement.classList.contains('dark'))

function toggleTheme() {
  isDark.value = document.documentElement.classList.toggle('dark')
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

const siteName = computed(() => appStore.siteName || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.siteLogo || '', { allowRelative: true, allowDataUrl: true }))
const siteSubtitle = computed(() => appStore.cachedPublicSettings?.site_subtitle || 'Subscription to API Conversion Platform')
const settingsLoaded = computed(() => appStore.publicSettingsLoaded)

const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  appStore.fetchPublicSettings()
})
</script>

<style scoped>
.pixel-scene {
  min-height: 100svh;
  @apply bg-gradient-radial from-primary-50 to-primary-100 dark:from-dark-800 dark:to-dark-950;
}

.pixel-landscape {
  height: clamp(14rem, 44vw, 80svh);
  mask-image: linear-gradient(transparent, black 16%);
  image-rendering: pixelated;
}

/* Stepped corners sit behind the content so menus and challenges aren't clipped. */
.pixel-panel {
  @apply relative isolate;
  --step: polygon(
    8px 0, calc(100% - 8px) 0, calc(100% - 8px) 8px, 100% 8px,
    100% calc(100% - 8px), calc(100% - 8px) calc(100% - 8px), calc(100% - 8px) 100%, 8px 100%,
    8px calc(100% - 8px), 0 calc(100% - 8px), 0 8px, 8px 8px
  );
}

.pixel-panel::before,
.pixel-panel::after {
  content: '';
  clip-path: var(--step);
  @apply absolute -z-10;
}

.pixel-panel::before {
  @apply -inset-0.5 -bottom-1.5 bg-accent-800 dark:bg-primary-600;
}

.pixel-panel::after {
  @apply inset-0 bg-white dark:bg-dark-900;
}

.pixel-panel :deep(.input-label) {
  @apply font-semibold text-accent-800 dark:text-dark-200;
}

.pixel-panel :deep(.input) {
  @apply h-12 rounded-md border-2 text-base sm:text-sm;
}

.pixel-panel :deep(.input:not(.input-error, .border-green-500, .border-red-500)) {
  @apply border-accent-300 focus:border-primary-600 dark:border-dark-600 dark:focus:border-primary-400;
}

.pixel-panel :deep(.pixel-submit) {
  @apply h-12 rounded-md border-2 border-primary-900 bg-primary-700 text-base font-bold text-white;
  @apply hover:bg-primary-800 enabled:active:translate-y-0.5 active:scale-100;
  @apply dark:border-primary-300 dark:bg-primary-400 dark:text-dark-950 dark:hover:bg-primary-300 dark:focus:ring-offset-dark-900;
  box-shadow: 0 3px 0 theme('colors.primary.900');
}

.pixel-panel :deep(.pixel-submit:enabled:active) {
  box-shadow: none;
}

.pixel-panel :deep(.btn-secondary) {
  @apply rounded-md;
}

.pixel-scene footer {
  text-shadow: 0 1px 3px theme('colors.dark.950');
}

@media (max-height: 820px) {
  .pixel-scene header {
    @apply py-4;
  }

  .pixel-scene main {
    @apply pt-1;
  }

  .pixel-panel {
    @apply py-6;
  }
}

.text-gradient {
  @apply bg-gradient-to-r from-primary-600 to-primary-500 bg-clip-text text-transparent;
}
</style>
