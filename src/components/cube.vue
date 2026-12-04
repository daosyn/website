<template>
  <div ref="cube">
    <div :style="{ width: cubeSize, height: cubeSize }">
      <div v-for="(row, y) in faceletMatrix" :key="y">
        <template v-for="facelet in row" :key="facelet.id">
          <router-link
            v-if="facelet.route"
            v-slot="{ href, navigate }"
            :to="facelet.route.path"
            custom
          >
            <a
              :href="href"
              :aria-label="facelet.route.meta?.title || facelet.route.name"
              :style="[faceletDimensions, facelet.isMoving]"
              :class="facelet.classes"
              @click="navigate"
            >
              {{ facelet.route.name }}
            </a>
          </router-link>
          <div
            v-else
            :style="[faceletDimensions, facelet.isMoving]"
            :class="facelet.classes"
          />
        </template>
      </div>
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
    faceletMatrix: new Array(6).fill().map((_, y) =>
      new Array(6).fill().map((__, x) => ({
        id: y * 6 + x,
        x,
        y,
        classes: [`color-${y}`, "facelet"],
        isMoving: { translate: "" },
        route: null,
      }))
    ),
    randomMovementHandler: null,
    pendingTimeouts: new Set(),
    faceletDimensions: null,
    cubeSize: null,
    size: null,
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
    window.removeEventListener("resize", this.setFaceletDimensions);
  },
  methods: {
    // initializers
    setRoutes() {
      const navigableRoutes = routes.filter((route) => Boolean(route.name));
      navigableRoutes.forEach((route) => {
        let x = Math.floor(Math.random() * 6);
        let y = Math.floor(Math.random() * 6);
        while (this.faceletMatrix[y][x].route) {
          x = Math.floor(Math.random() * 6);
          y = Math.floor(Math.random() * 6);
        }
        this.faceletMatrix[y][x].route = route;
        this.faceletMatrix[y][x].classes.push("link");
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
      this.size = windowCalculation / 6 - 0.035;
      this.faceletDimensions = {
        width: this.size + "px",
        height: this.size + "px",
      };
    },
    scheduleStep(fn) {
      const timeoutId = setTimeout(() => {
        this.pendingTimeouts.delete(timeoutId);
        fn();
      }, this.TRANSFORM_TIMER);
      this.pendingTimeouts.add(timeoutId);
    },

    // vertical movement
    moveY(column, size) {
      for (const facelet of this.faceletMatrix) {
        facelet[column].isMoving.translate = `0 ${size / 4}px`;
      }
      this.scheduleStep(() => {
        const down = size > 0;
        const lastIndex = this.faceletMatrix.length - 1;
        let prev = this.faceletMatrix[down ? lastIndex : 0][column];
        for (
          let i = down ? 0 : lastIndex;
          down ? i <= lastIndex : i >= 0;
          down ? i++ : i--
        ) {
          let temp = this.faceletMatrix[i][column];
          this.faceletMatrix[i][column] = prev;
          this.faceletMatrix[i][column].isMoving.translate = "";
          prev = temp;
        }
      });
    },
    moveUp(column) {
      this.moveY(column, -this.size);
    },
    moveDown(column) {
      this.moveY(column, this.size);
    },

    // horizontal movement
    moveX(row, size) {
      this.faceletMatrix[row].forEach((facelet) => {
        facelet.isMoving.translate = `${size / 4}px 0`;
      });
      this.scheduleStep(() => {
        this.faceletMatrix[row].forEach((facelet) => {
          facelet.isMoving.translate = "";
        });
        if (size > 0) {
          this.faceletMatrix[row].unshift(this.faceletMatrix[row].pop());
        } else {
          this.faceletMatrix[row].push(this.faceletMatrix[row].shift());
        }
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
.facelet {
  box-sizing: border-box;
  position: relative;
  display: inline-block;
  border: 5px solid black;
  font-size: 2vw;
  font-weight: bold;
  color: black;
  text-decoration: none;
  vertical-align: bottom;
  transition: translate 0.25s ease, transform 0.15s ease;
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
