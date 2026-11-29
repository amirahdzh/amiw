<script setup lang="ts">
import { ref } from "vue";
import { Dialog, DialogContent, DialogDescription, DialogTitle, DialogTrigger } from "~/components/ui/dialog";
import { CONTACT_EMAIL } from "~/utils/site";

defineOptions({ inheritAttrs: false });
const title = ref("");
const body = ref("");
const fieldClass = "mt-1.5 block w-full rounded-md border border-muted-foreground/60 bg-background px-3 py-2 text-base font-normal focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring";

function openDraft() {
  const subject = encodeURIComponent(title.value);
  const message = encodeURIComponent(body.value.replace(/\r?\n/g, "\r\n"));
  window.location.href = `mailto:${CONTACT_EMAIL}?subject=${subject}&body=${message}`;
}
</script>

<template>
  <Dialog>
    <DialogTrigger as-child>
      <button type="button" v-bind="$attrs">Contact Me</button>
    </DialogTrigger>
    <DialogContent class="max-h-[90dvh] w-[calc(100%-2rem)] overflow-y-auto rounded-xl p-6 sm:p-8">
      <DialogTitle class="pr-6 font-mono text-2xl font-bold">Contact Me</DialogTitle>
      <DialogDescription class="text-sm text-muted-foreground">
        Your email app will open a draft to <strong>{{ CONTACT_EMAIL }}</strong> for you to review and send.
      </DialogDescription>
      <form class="grid gap-4" @submit.prevent="openDraft">
        <label class="text-sm font-semibold">
          Title
          <input v-model="title" type="text" required :class="fieldClass" />
        </label>
        <label class="text-sm font-semibold">
          Body
          <textarea v-model="body" rows="5" required :class="fieldClass" />
        </label>
        <button type="submit" class="btn-solid justify-self-start px-5 py-3">
          Send it via Email
          <Icon name="lucide:external-link" aria-hidden="true" class="h-4 w-4" />
        </button>
      </form>
    </DialogContent>
  </Dialog>
</template>
