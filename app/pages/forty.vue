<!--
  Forty: a live demo of a new song, one take on two mics, played as it was
  recorded: only the guitar brought up, the ends trimmed, and the whole thing
  raised to a normal listening volume.

  Unlisted, not private, like /seven-inch: nothing links to it, it's noindexed
  (nuxt.config.ts) and so is its audio (public/customHttp.json), but anyone
  with the URL can play it.
-->

<template>
  <div>
    <ShorelineBand title="Forty" image="/images/site/woods-wide-2400.jpg" image-position="50% 22%" />

    <div class="reading">
      <p class="centre intro">
        A live demo of a new song: guitar and voice, one take, two mics.
      </p>

      <audio src="/forty/forty-demo.mp3" controls preload="metadata" />
    </div>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ navOver: true })

usePageSeo({
  title: 'Forty (live demo) | Havre De Grace',
  description: 'A live demo of Forty, a new Havre De Grace song.',
})
</script>

<style scoped>
.centre {
  text-align: center;
  text-wrap: balance;
}

.intro {
  color: var(--soft);
}

audio {
  display: block;
  width: 100%;
  margin-top: 40px;
}
</style>
