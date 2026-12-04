<template>
  <div ref="content" class="youtube-container">
    <iframe
      v-show="loaded"
      :width="size"
      :height="size"
      :src="`https://www.youtube.com/embed/videoseries?list=${playlistId}`"
      title="YouTube video player"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      @load="handleLoad"
    />
    <loader v-show="!loaded"></loader>
  </div>
</template>

<script>
import loader from "@/components/loader.vue";

export default {
  components: {
    loader,
  },
  props: {
    playlistId: {
      type: String,
      required: true,
    },
  },
  data() {
    return {
      loaded: false,
      size: null,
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
  },
  unmounted() {
    if (this.resizeObserver) {
      this.resizeObserver.disconnect();
    } else {
      window.removeEventListener("resize", this.handleResize);
    }
  },
  methods: {
    handleLoad() {
      this.loaded = true;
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
.youtube-container {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
