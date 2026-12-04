<template>
  <div class="mastodon-container">
    <iframe
      v-show="loaded && !failed"
      class="mastodon-iframe"
      width="100%"
      src="https://www.mastofeed.com/apiv2/feed?userurl=https%3A%2F%2Fmastodon.social%2Fusers%2Fdaosyn&theme=dark&size=100&header=false&replies=false&boosts=false"
      title="mastodon feed"
      frameborder="0"
      sandbox="allow-top-navigation allow-scripts allow-popups allow-popups-to-escape-sandbox"
      @load="handleLoad"
      @error="handleError"
    />
    <p v-if="failed" class="fallback">
      feed unavailable —
      <a
        href="https://mastodon.social/@daosyn"
        target="_blank"
        rel="noopener noreferrer"
      >
        view @daosyn on mastodon
      </a>
    </p>
    <loader v-else-if="!loaded"></loader>
  </div>
</template>

<script>
import loader from "@/components/loader.vue";

export default {
  components: {
    loader,
  },
  data() {
    return {
      loaded: false,
      failed: false,
      timeoutId: null,
    };
  },
  mounted() {
    this.timeoutId = setTimeout(() => {
      if (!this.loaded) {
        this.failed = true;
      }
    }, 8000);
  },
  unmounted() {
    clearTimeout(this.timeoutId);
  },
  methods: {
    handleLoad() {
      clearTimeout(this.timeoutId);
      this.loaded = true;
      this.failed = false;
    },
    handleError() {
      clearTimeout(this.timeoutId);
      this.failed = true;
    },
  },
};
</script>

<style scoped>
.mastodon-container {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.mastodon-iframe {
  width: 100%;
  height: 100%;
  aspect-ratio: 1;
}

.fallback a {
  color: #ffffff;
}
</style>
