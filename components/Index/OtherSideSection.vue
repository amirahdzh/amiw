<template>
  <section id="other-side" class="w-full bg-background py-16 md:py-20">
    <div class="mx-auto max-w-6xl px-6" data-reveal-group>
      <div data-reveal class="max-w-2xl border-l-2 border-pink pl-6 md:pl-8">
        <p class="eyebrow">The other side</p>
        <h2 class="mt-3 font-mono text-2xl font-bold leading-snug text-foreground md:text-3xl">
          Amiw also likes to think and write.
        </h2>
        <p class="mt-4 max-w-[42ch] text-lg leading-relaxed text-muted-foreground">
          Some thoughts live elsewhere.
        </p>
        <div class="mt-6 flex flex-wrap items-center gap-3">
          <button
            type="button"
            disabled
            aria-describedby="other-side-status"
            class="btn-outline cursor-not-allowed px-6 py-3 text-base opacity-60"
          >
            See her &lsquo;art&rsquo;
            <Icon name="lucide:arrow-up-right" class="h-4 w-4" />
          </button>
          <span id="other-side-status" class="font-mono text-sm text-muted-foreground">
            Coming soon, elsewhere.
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
