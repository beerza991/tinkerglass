<script lang="ts">
  // The explicit "yes" for an untested firmware: at connect (before ADB is enabled over DUML)
  // or, when the connection came without that question, before the first install.
  import { app } from "#web/app.svelte.ts";
  import { i18n } from "#web/i18n.svelte.ts";
  import Icon from "./Icon.svelte";
  const q = $derived(app.fwQuestion!);
  const m = $derived(i18n.m.fwDialog);
</script>

<div class="scrim" role="presentation">
  <div class="card dialog" role="alertdialog" aria-labelledby="fw-title" aria-describedby="fw-body" aria-modal="true">
    <span class="ico"><Icon name="alert" size={28} /></span>
    <h2 id="fw-title">{q.fw.version ? m.untestedTitle(q.fw.version) : m.unknownTitle}</h2>
    <div id="fw-body" class="stack tight">
      <p>{m.body(q.fw.latest)}</p>
      <p><strong>{m.safeLabel}</strong> {m.safeChoice(q.fw.latest)}</p>
      {#if q.when === "connect"}
        <p class="small muted">{m.connectHint}</p>
      {:else}
        <p class="small muted">{m.installHint}</p>
      {/if}
    </div>
    <div class="row">
      <button class="primary" onclick={() => app.answerFirmware(false)}>{m.stopHere}</button>
      <button class="danger" onclick={() => app.answerFirmware(true)}>{q.when === "connect" ? m.continueAnyway : m.installAnyway}</button>
    </div>
  </div>
</div>

<style>
  .scrim { position: fixed; inset: 0; background: color-mix(in srgb, var(--bg) 60%, rgb(0 0 0 / 0.35)); backdrop-filter: blur(3px); display: grid; padding: 16px; z-index: 20; overflow-y: auto; }
  /* auto margins centre it and, unlike place-items, never push its top off a short screen */
  .dialog { margin: auto; max-width: 560px; box-shadow: var(--shadow-lg); border-top: 5px solid var(--warn); padding: 26px; }
  .tight { gap: 8px; }
  .ico { display: inline-grid; place-items: center; width: 52px; height: 52px; border-radius: 14px; background: var(--warn-soft); color: var(--warn); }
</style>
