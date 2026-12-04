<template>
  <div class="home-view">
    <h1>// life often scrambles itself //</h1>
    <h2>
      {{ today }}
    </h2>
    <img src="/images/inmato.jpg" alt="inmato" />
  </div>
</template>

<script>
export default {
  data: () => ({
    months: [
      "january",
      "february",
      "march",
      "april",
      "may",
      "june",
      "july",
      "august",
      "september",
      "october",
      "november",
      "december",
    ],
  }),
  computed: {
    today() {
      const date = new Date();
      return `${date.getDate()} ${
        this.months[date.getMonth()]
      } ${date.getFullYear()}`;
    },
  },
};
</script>

<style scoped>
.home-view {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 0;
}

h1 {
  color: crimson;
  text-decoration: none;
  font-size: 3vh;
}

h2 {
  font-size: 2vh;
}

img {
  max-width: 69%;
  max-height: 72%;
  width: auto;
  height: auto;
  object-fit: contain;
}
</style>
