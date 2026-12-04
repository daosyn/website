<template>
  <div v-if="isLandscape" id="desktop-container">
    <cube id="cube-container" />
    <div id="content-container">
      <div id="content-frame">
        <router-view />
      </div>
    </div>
  </div>
  <div v-else id="mobile-container">
    <div id="content-container">
      <div id="content-frame">
        <router-view />
      </div>
    </div>
    <cube id="cube-container" />
  </div>
</template>

<script>
import cube from "@/components/cube.vue";

export default {
  components: {
    cube,
  },
  data: () => ({
    isLandscape: window.innerWidth > window.innerHeight,
  }),
  mounted() {
    window.addEventListener("resize", this.handleResize);
  },
  unmounted() {
    window.removeEventListener("resize", this.handleResize);
  },
  methods: {
    handleResize() {
      this.isLandscape = window.innerWidth > window.innerHeight;
    },
  },
};
</script>

<style>
html,
body {
  background-color: #252525;
  height: 95vh;
}

@font-face {
  font-family: "savior";
  src: local("savior"), url(/fonts/savior.woff) format("woff");
}

#app {
  height: 95vh;
}

#app,
#desktop-container,
#mobile-container {
  font-family: "savior", sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #ffffff;
  display: grid;
  height: 95vh;
}

#desktop-container {
  grid-template-columns: 50% 50%;
  grid-template-rows: 100%;
}

#mobile-container {
  grid-template-columns: 100%;
  grid-template-rows: 50% 50%;
}

#content-container,
#cube-container {
  margin: 1vw;
  min-width: 0;
  min-height: 0;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

#content-container {
  container-type: size;
  overflow: hidden;
}

#content-frame {
  width: 100cqmin;
  height: 100cqmin;
  overflow-x: hidden;
  overflow-y: auto;
  display: flex;
  justify-content: center;
  align-items: center;
}

#cube-container {
  overflow: hidden;
}
</style>
