<template>
  <div ref="cube">
    <div class="cube-board" :style="{ width: cubeSize, height: cubeSize }">
      <template v-for="facelet in facelets" :key="facelet.id">
        <router-link
          v-if="facelet.route"
          v-slot="{ href, navigate }"
          :to="facelet.route.path"
          custom
        >
          <a
            :href="href"
            :aria-label="facelet.route.meta?.title || facelet.route.name"
            :style="faceletStyle(facelet)"
            :class="[
              facelet.classes,
              { 'no-translate-transition': facelet.noTransition },
            ]"
            @click="navigate"
          >
            {{ facelet.route.name }}
          </a>
        </router-link>
        <div
          v-else
          :style="faceletStyle(facelet)"
          :class="[
            facelet.classes,
            { 'no-translate-transition': facelet.noTransition },
          ]"
        />
      </template>
    </div>
  </div>
</template>

<script>
import { routes } from "@/router/index.js";

export default {
  name: "Cube",
  data: () => ({
    MOVE_TIMER: 1000,
    TRANSFORM_TIMER: 250,
    facelets: new Array(36).fill().map((_, idx) => {
      const x = idx % 6;
      const y = Math.floor(idx / 6);
      return {
        id: idx,
        x,
        y,
        classes: [`color-${y}`, "facelet"],
        translate: "",
        noTransition: false,
        route: null,
      };
    }),
    randomMovementHandler: null,
    pendingTimeouts: new Set(),
    pendingRafs: new Set(),
    cubeSize: null,
    size: 0,
  }),
  mounted() {
    this.setRoutes();
    this.setRandomMovement();
    window.addEventListener("resize", this.setFaceletDimensions);
    this.$nextTick(() => this.setFaceletDimensions());
  },
  unmounted() {
    clearInterval(this.randomMovementHandler);
    this.pendingTimeouts.forEach((timeoutId) => clearTimeout(timeoutId));
    this.pendingTimeouts.clear();
    this.pendingRafs.forEach((rafId) => cancelAnimationFrame(rafId));
    this.pendingRafs.clear();
    window.removeEventListener("resize", this.setFaceletDimensions);
  },
  methods: {
    // initializers
    setRoutes() {
      const navigableRoutes = routes.filter((route) => Boolean(route.name));
      navigableRoutes.forEach((route) => {
        let idx = Math.floor(Math.random() * 36);
        while (this.facelets[idx].route) {
          idx = Math.floor(Math.random() * 36);
        }
        this.facelets[idx].route = route;
        this.facelets[idx].classes.push("link");
      });
    },
    setRandomMovement() {
      this.randomMovementHandler = setInterval(() => {
        const index = Math.floor(Math.random() * 6);
        const direction = Math.floor(Math.random() * 2);
        const axis = Math.floor(Math.random() * 2);
        if (axis) {
          direction ? this.moveLeft(index) : this.moveRight(index);
        } else {
          direction ? this.moveUp(index) : this.moveDown(index);
        }
      }, this.MOVE_TIMER);
    },
    setFaceletDimensions() {
      if (!this.$refs.cube) return;
      const windowCalculation =
        (this.$refs.cube.clientWidth > this.$refs.cube.clientHeight
          ? this.$refs.cube.clientHeight
          : this.$refs.cube.clientWidth) - 0.25;
      this.cubeSize = windowCalculation + "px";
      this.size = windowCalculation / 6;
    },
    faceletStyle(facelet) {
      return {
        width: this.size + "px",
        height: this.size + "px",
        left: facelet.x * this.size + "px",
        top: facelet.y * this.size + "px",
        translate: facelet.translate || undefined,
      };
    },
    scheduleStep(fn) {
      const timeoutId = setTimeout(() => {
        this.pendingTimeouts.delete(timeoutId);
        fn();
      }, this.TRANSFORM_TIMER);
      this.pendingTimeouts.add(timeoutId);
    },
    scheduleRaf(fn) {
      const rafId = requestAnimationFrame(() => {
        this.pendingRafs.delete(rafId);
        fn();
      });
      this.pendingRafs.add(rafId);
    },
    resetWithoutTransition(targets, updateCoord) {
      targets.forEach((facelet) => {
        facelet.noTransition = true;
        facelet.translate = "";
        updateCoord(facelet);
      });
      // Wait one painted frame before re-enabling translate transitions so reset never animates backwards.
      this.scheduleRaf(() => {
        this.scheduleRaf(() => {
          targets.forEach((facelet) => {
            facelet.noTransition = false;
          });
        });
      });
    },

    // vertical movement
    moveY(column, delta) {
      const targets = this.facelets.filter((facelet) => facelet.x === column);
      targets.forEach((facelet) => {
        facelet.translate = `0 ${delta / 4}px`;
      });
      this.scheduleStep(() => {
        const step = delta > 0 ? 1 : -1;
        this.resetWithoutTransition(targets, (facelet) => {
          facelet.y = (facelet.y + step + 6) % 6;
        });
      });
    },
    moveUp(column) {
      this.moveY(column, -this.size);
    },
    moveDown(column) {
      this.moveY(column, this.size);
    },

    // horizontal movement
    moveX(row, delta) {
      const targets = this.facelets.filter((facelet) => facelet.y === row);
      targets.forEach((facelet) => {
        facelet.translate = `${delta / 4}px 0`;
      });
      this.scheduleStep(() => {
        const step = delta > 0 ? 1 : -1;
        this.resetWithoutTransition(targets, (facelet) => {
          facelet.x = (facelet.x + step + 6) % 6;
        });
      });
    },
    moveLeft(row) {
      this.moveX(row, -this.size);
    },
    moveRight(row) {
      this.moveX(row, this.size);
    },
  },
};
</script>

<style>
.cube-board {
  position: relative;
}

.facelet {
  box-sizing: border-box;
  position: absolute;
  border: 5px solid black;
  font-size: 2vw;
  font-weight: bold;
  color: black;
  text-decoration: none;
  will-change: translate, transform;
  transition: translate 0.25s ease, transform 0.15s ease;
}

.no-translate-transition {
  transition: transform 0.15s ease !important;
}

.link:hover,
.link:focus-visible {
  cursor: pointer;
  transform: rotate(15deg);
}

.link:focus-visible {
  outline: 2px solid white;
  outline-offset: -2px;
}

.color-0 {
  background-color: red;
}

.color-1 {
  background-color: blue;
}

.color-2 {
  background-color: white;
}

.color-3 {
  background-color: orange;
}

.color-4 {
  background-color: green;
}

.color-5 {
  background-color: yellow;
}
</style>
