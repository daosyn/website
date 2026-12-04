<template>
  <div ref="content" class="lastfm-container">
    <a
      v-if="!failed"
      href="https://www.last.fm/user/daosyn"
      target="_blank"
      rel="noopener noreferrer"
    >
      <img
        v-show="loaded"
        alt="lastfm collage"
        src="https://www.tapmusic.net/collage.php?user=daosyn&type=1month&size=3x3"
        :height="size"
        :width="size"
        @load="handleLoad"
        @error="handleError"
      />
    </a>
    <p v-if="failed" class="fallback">
      collage unavailable —
      <a
        href="https://www.last.fm/user/daosyn"
        target="_blank"
        rel="noopener noreferrer"
      >
        view @daosyn on last.fm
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
      size: null,
      timeoutId: null,
      resizeObserver: null,
    };
  },
  mounted() {
    this.handleResize();
    if (typeof ResizeObserver !== "undefined" && this.$refs.content) {
      this.resizeObserver = new ResizeObserver(this.handleResize);
      this.resizeObserver.observe(this.$refs.content);
    } else {
      window.addEventListener("resize", this.handleResize);
    }

    this.timeoutId = setTimeout(() => {
      if (!this.loaded) {
        this.failed = true;
      }
    }, 8000);
  },
  unmounted() {
    clearTimeout(this.timeoutId);
    if (this.resizeObserver) {
      this.resizeObserver.disconnect();
    } else {
      window.removeEventListener("resize", this.handleResize);
    }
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
    handleResize() {
      if (!this.$refs.content) return;
      this.size =
        this.$refs.content.clientWidth > this.$refs.content.clientHeight
          ? this.$refs.content.clientHeight
          : this.$refs.content.clientWidth;
    },
  },
};
</script>

<style scoped>
.lastfm-container {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.fallback a {
  color: #ffffff;
}
</style>
