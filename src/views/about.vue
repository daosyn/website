<template>
  <div class="about-container">
    <h1>hey! my name is brandon</h1>
    <img src="/images/me.jpg" alt="me" />
    <p>
      i like learning new things with full focus, then picking up the next
      thing soon after
    </p>
    <p>my obsessions include, but are not limited to:</p>
    <p>
      bouldering, yo-yos, beyblade, magic the gathering, [og/table] tennis,
      playing guitar
    </p>
  </div>
</template>

<style scoped>
.about-container {
  width: 100%;
  height: 100%;
  box-sizing: border-box;
  padding: 2cqmin;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.8cqmin;
  overflow-y: auto;
  font-size: clamp(13px, 2.5cqmin, 24px);
}

h1,
p {
  margin: 0;
}

h1 {
  font-size: clamp(16px, 3.4cqmin, 32px);
}

img {
  max-width: 50%;
  max-height: 44%;
  width: auto;
  height: auto;
  object-fit: contain;
}
</style>
