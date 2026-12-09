<script setup lang="ts">
/**
 * Root app component.
 *
 * Sets global HTML attributes (lang, dark class) and body styles (antialiased).
 * Renders NuxtPage with UApp wrapper (toaster disabled).
 */
import config from "../ipsumify.config";

const route = useRoute();

/**
 * Absolute canonical URL for the current route. The prerendered shell carries the
 * canonical from app.head (swapped per page in nuxt.config.ts); this keeps it
 * absolute and correct as the client navigates between pages. (It was first added
 * because @nuxtjs/seo, removed in 2.7.2, emitted a relative one under `ssr: false`.)
 */
const canonicalHref = computed(() => {
  // One address per page: /technical-details/ and /technical-details are the same
  const path = route.path.length > 1 ? route.path.replace(/\/+$/, "") : route.path;
  return new URL(path, config.url).href;
});

/**
 * Plain title template: every page title already names the site, so it is used
 * as-is. (This guarded against @nuxtjs/seo's "%s %separator %siteName", which left
 * a literal "%siteName" in the tab under `ssr: false`; kept so no module can
 * reintroduce a template.)
 */
useHead({
  titleTemplate: "%s",
  htmlAttrs: {
    lang: "en",
    class: "dark",
  },
  bodyAttrs: {
    class: "antialiased",
  },
  link: [{ rel: "canonical", href: canonicalHref, tagPriority: "high" }],
});
</script>

<template>
  <UApp :toaster="null">
    <NuxtErrorBoundary>
      <NuxtPage />
      <template #error="{ error, clearError }">
        <div class="min-h-screen bg-[#0a0a0a] flex items-center justify-center px-6">
          <div class="max-w-md text-center">
            <h1 class="text-4xl font-bold text-[#fafafa] mb-4">Oops!</h1>
            <p class="text-[#d1d5db] mb-6">
              {{ error?.message || "Something went wrong. Please try refreshing the page." }}
            </p>
            <button
              class="rounded-lg bg-[#00d4aa] px-4 py-2 text-[#0a0a0a] hover:bg-[#00c299]"
              @click="clearError"
            >
              Try Again
            </button>
          </div>
        </div>
      </template>
    </NuxtErrorBoundary>
  </UApp>
</template>
