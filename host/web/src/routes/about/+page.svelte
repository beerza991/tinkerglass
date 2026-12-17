<script lang="ts">
  import { i18n } from "#web/i18n.svelte.ts";
  import { SOURCE_URL } from "#web/site.ts";

  const m = $derived(i18n.m.aboutPage);
</script>

<svelte:head><title>{m.pageTitle}</title></svelte:head>

<section class="wrap stack page">
  <h1>{m.title}</h1>
  <p>{m.intro}</p>

  <h2>{m.creditsTitle}</h2>
  <p>{m.creditsIntro}</p>
  <ul>
    <li><strong>toolya</strong> — <a href="https://toolya.dev">https://toolya.dev</a>, {m.toolyaDesc}</li>
    <li><strong>natartos</strong>, {m.natartosDesc}</li>
  </ul>
  <p class="small muted">{m.notices}</p>

  <h2>{m.licenseTitle}</h2>
  <p>
    {m.licenseBefore}<strong>{m.noWarranty}</strong>{m.licenseMid}<a href="https://www.gnu.org/licenses/agpl-3.0.html">{m.gnuAgpl}</a>{m.licenseAfter}
  </p>
  <p>
    {m.sourceCode} {#if SOURCE_URL}<a href={SOURCE_URL}>{SOURCE_URL}</a>{:else}{m.sourceFallback}{/if}.
  </p>

  <h2>{m.trademarksTitle}</h2>
  <p class="small muted">{m.trademarksText}</p>
</section>
