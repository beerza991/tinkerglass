<script lang="ts">
  import { asset, resolve } from "$app/paths";
  import Icon, { type IconName } from "#web/components/Icon.svelte";
  import { i18n } from "#web/i18n.svelte.ts";
  import { DISCORD_URL, REPO_URL } from "#web/site.ts";
  import firmware from "../../../../contract/firmware.json";

  const m = $derived(i18n.m.home);
</script>

<svelte:head>
  <title>{m.pageTitle}</title>
  <meta name="description" content={m.metaDesc} />
</svelte:head>

<section class="hero">
  <div class="wrap hero-in">
    <div class="copy">
      <span class="eyebrow">{m.eyebrow(firmware.latest)}</span>
      <h1>{m.heroTitleBefore}<span class="grad-text">{m.heroTitleGrad}</span></h1>
      <p class="lede">{m.heroLede}</p>
      <div class="row cta">
        <a class="btn primary big" href={resolve("/app")}><Icon name="plug" /> {m.openApp}</a>
        <a class="btn big" href={resolve("/mods")}>{m.seeMods}</a>
      </div>
      <p class="small muted">{m.worksIn}
        <a href={REPO_URL}>{m.openSource}</a>.</p>
    </div>
    <div class="art">
      <div class="art-frame">
        <img src={asset("filmfly-drone.jpg")} alt="FILMFLY THAILAND — FILMFLY DRONE #BeerZaFPV" />
      </div>
    </div>
  </div>
</section>

<section class="wrap block">
  <h2>{m.whatYouGet}</h2>
  <div class="grid three">
    {#each m.features as f (f.title)}
      <div class="card feature">
        <span class="ico"><Icon name={f.icon as IconName} size={22} /></span>
        <h3>{f.title}</h3>
        <p class="muted">{f.text}</p>
      </div>
    {/each}
  </div>
</section>

<section class="wrap block">
  <h2>{m.threeSteps}</h2>
  <ol class="steps">
    {#each m.steps as s, i (s.title)}
      <li><span class="n">{i + 1}</span><div><h3>{s.title}</h3><p class="muted">{s.text}</p></div></li>
    {/each}
  </ol>
</section>

<section class="wrap block">
  <h2>{m.builtSafe}</h2>
  <div class="grid two">
    {#each m.safety as f (f.title)}
      <div class="safe">
        <span class="ico"><Icon name={f.icon as IconName} size={20} /></span>
        <div><h3>{f.title}</h3><p class="muted">{f.text}</p></div>
      </div>
    {/each}
  </div>
</section>

<section class="wrap block">
  <div class="card community">
    <div>
      <h2>{m.joinCommunity}</h2>
      <p class="muted">{m.communityText}</p>
    </div>
    <div class="row cta">
      <a class="btn primary big" href={DISCORD_URL}><Icon name="discord" /> {m.joinDiscord}</a>
      <a class="btn big" href={REPO_URL}><Icon name="github" /> GitHub</a>
    </div>
  </div>
</section>

<section class="wrap block">
  <div class="card need">
    <h3>{m.whatYouNeed}</h3>
    <ul>
      <li>{m.needFw(firmware.latest)}</li>
      <li>{m.needBrowser}</li>
      <li>{m.needWinBefore}<b>{m.needWinBold}</b>{m.needWinAfter} (<a href="https://zadig.akeo.ie">Zadig</a>)</li>
    </ul>
  </div>
  <p class="small muted fine">{m.disclaimer}</p>
</section>

<style>
  /* a faint HUD grid that fades out towards the edges, behind the glow */
  .hero::before { content: ""; position: absolute; inset: 0; pointer-events: none;
    background-image: linear-gradient(var(--grid) 1px, transparent 1px), linear-gradient(90deg, var(--grid) 1px, transparent 1px);
    background-size: 44px 44px; -webkit-mask-image: radial-gradient(70% 90% at 70% 40%, #000, transparent 75%); mask-image: radial-gradient(70% 90% at 70% 40%, #000, transparent 75%); }
  .hero-in { position: relative; }
  .hero { position: relative; overflow: hidden; border-bottom: 1px solid var(--line);
    background: radial-gradient(55% 75% at 80% 30%, var(--hero-glow), transparent 70%), radial-gradient(45% 60% at 100% 100%, var(--hero-glow-2), transparent 70%),
      radial-gradient(40% 60% at 0% 100%, var(--hero-glow-2), transparent 70%), radial-gradient(50% 50% at 10% 0%, var(--hero-glow), transparent 70%); }
  .hero-in { display: grid; grid-template-columns: 1.15fr 0.85fr; gap: 40px; align-items: center; padding-block: 64px 56px; }
  .copy { display: grid; gap: 20px; }
  .lede { font-size: 18.5px; color: var(--muted); line-height: 1.55; }
  .cta { gap: 12px; }
  .art-frame { max-width: 460px; margin-inline: auto; border-radius: 18px; overflow: hidden; border: 1.5px solid color-mix(in srgb, var(--accent) 45%, var(--line)); background: #000; box-shadow: 0 24px 48px var(--hero-glow); animation: float 6s ease-in-out infinite; }
  .art-frame img { display: block; width: 100%; height: auto; }
  @keyframes float { 50% { transform: translateY(-8px); } }
  @keyframes pulse { 50% { transform: scale(1.12); opacity: 0.75; } }
  .block { padding-top: 56px; display: grid; gap: 20px; }
  /* section headings: a short gradient bar above */
  .block > h2::before { content: ""; display: block; width: 36px; height: 4px; border-radius: 4px; background: var(--grad); margin-bottom: 12px; }
  .grid { display: grid; gap: 16px; }
  .three { grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr)); }
  .two { grid-template-columns: repeat(auto-fit, minmax(min(340px, 100%), 1fr)); gap: 24px 32px; }
  .ico { display: inline-grid; place-items: center; width: 40px; height: 40px; border-radius: 11px; background: var(--accent-soft); color: var(--accent); flex: none; }
  .feature .ico { background: var(--accent) var(--grad); color: var(--accent-ink); box-shadow: var(--glow); }
  .feature { gap: 10px; transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s; }
  .feature { position: relative; overflow: hidden; }
  .feature::after { content: ""; position: absolute; inset: -40% -20% auto auto; width: 160px; height: 160px; border-radius: 50%; pointer-events: none;
    background: radial-gradient(circle, var(--hero-glow), transparent 70%); opacity: 0; transition: opacity 0.3s; }
  .feature:hover { transform: translateY(-3px); box-shadow: var(--shadow-lg); border-color: color-mix(in srgb, var(--accent) 45%, var(--line)); }
  .feature:hover::after { opacity: 1; }
  .safe { padding: 14px; border-radius: var(--r-sm); border: 1px solid var(--line); background: var(--surface); transition: border-color 0.2s; }
  .safe:hover { border-color: color-mix(in srgb, var(--accent) 45%, var(--line)); }
  .steps { list-style: none; margin: 0; padding: 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr)); gap: 16px; }
  .steps li { display: flex; gap: 14px; align-items: flex-start; }
  .n { display: inline-grid; place-items: center; width: 34px; height: 34px; border-radius: 50%; background: var(--accent) var(--grad); color: var(--accent-ink); font-weight: 750; flex: none; box-shadow: var(--glow); }
  .steps h3 { margin-bottom: 4px; }
  .safe { display: flex; gap: 14px; align-items: flex-start; }
  .safe h3 { margin-bottom: 2px; }
  /* the community band: the hero's glow and grid in small, so the page ends where it began */
  .community { position: relative; overflow: hidden; display: flex; flex-wrap: wrap; gap: 20px 32px; align-items: center; justify-content: space-between;
    padding: 28px 32px; border-color: color-mix(in srgb, var(--accent) 35%, var(--line));
    background: radial-gradient(60% 120% at 100% 0%, var(--hero-glow), transparent 70%), radial-gradient(50% 120% at 0% 100%, var(--hero-glow-2), transparent 70%), var(--surface); }
  .community > div:first-child { flex: 1 1 380px; display: grid; gap: 8px; }
  .community p { max-width: 60ch; }
  ul { margin: 0; padding-left: 18px; display: grid; gap: 6px; }
  .fine { padding-top: 8px; }
  @media (max-width: 800px) {
    .hero-in { grid-template-columns: 1fr; padding-block: 36px 28px; gap: 24px; }
    .art { order: -1; }
    .art-frame { max-width: 340px; }
    .block { padding-top: 40px; }
    .community { padding: 22px 20px; }
  }
</style>
