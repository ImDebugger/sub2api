<template>
  <svg aria-hidden="true" class="h-4 w-4 text-accent-500 dark:text-dark-400" viewBox="0 0 16 16" fill="currentColor">
    <g v-if="name === 'mail'">
      <path fill-rule="evenodd" d="M0 2h16v12H0zM2 4v8h12V4z" />
      <path d="M2 4h2v1h2v2h4V5h2V4h2v2h-2v1h-2v2H6V7H4V6H2z" />
    </g>
    <g v-else>
      <path fill-rule="evenodd" d="M2 6h2V2h2V0h4v2h2v4h2v10H2zM6 2v4h4V2zM4 8v6h8V8z" />
      <path d="M7 10h2v2H7z" />
    </g>
  </svg>
</template>

<script setup lang="ts">
defineProps<{ name: 'mail' | 'lock' }>()
</script>
