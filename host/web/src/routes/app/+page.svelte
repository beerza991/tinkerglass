<script lang="ts">
  import { afterNavigate } from "$app/navigation";
  import { app } from "#web/app.svelte.ts";
  import ErrorNote from "#web/components/ErrorNote.svelte";
  import Connect from "#web/components/Connect.svelte";
  import FirmwareDialog from "#web/components/FirmwareDialog.svelte";
  import Icon from "#web/components/Icon.svelte";
  import Install from "#web/components/Install.svelte";
  import MarketplaceInstall from "#web/components/MarketplaceInstall.svelte";
  import Overview from "#web/components/Overview.svelte";
  import Working from "#web/components/Working.svelte";
  import { i18n } from "#web/i18n.svelte.ts";

  const m = $derived(i18n.m.appPage);

  const ua = typeof navigator !== "undefined" ? navigator.userAgent : "";
  const webusb = typeof navigator !== "undefined" && "usb" in navigator && window.isSecureContext;
  // every iOS browser is Safari underneath (iPadOS also says "Macintosh", but has touch)
  const ios = /iPhone|iPad|iPod/.test(ua) || (/Macintosh/.test(ua) && navigator.maxTouchPoints > 1);

  // a press on a control an operation disabled points at its progress, so the wait does not look
  // like a dead button (Chromium sends pointer events to disabled controls, no clicks)
  const blockedPress = (e: PointerEvent) => {
    if (app.busy && e.target instanceof Element && e.target.closest("button:disabled, input:disabled")) app.nudges++;
  };

  const demo = import.meta.env.DEV && typeof location !== "undefined" && location.search.includes("demo=");
  if (demo)
    void import("#web/demo.ts").then((m) => m.demo(new URLSearchParams(location.search).get("demo") ?? ""));

  afterNavigate((nav) => {
    if (!demo && nav.to?.route.id === "/app" && app.status?.installed &&
        (app.screen === "install" || app.screen === "marketplace")) {
      app.screen = "overview";
    }
  });
</script>

<svelte:head><title>{m.pageTitle}</title></svelte:head>

<svelte:document onpointerdowncapture={blockedPress} />

<section class="wrap stack page">
  <!-- the marketplace page shows it beside its buttons -->
  {#if app.error && app.screen !== "working" && app.screen !== "marketplace"}
    <ErrorNote text={app.error} ondismiss={() => { app.error = null; }} />
  {/if}

  {#if !webusb && !app.dev}
    <div class="stack unsupported">
      <span class="ico bad"><Icon name="unlink" size={24} /></span>
      {#if ios}
        <h1>{m.iosTitle}</h1>
        <p class="lead">{m.iosLead}</p>
      {:else if typeof window !== "undefined" && !window.isSecureContext}
        <h1>{m.httpsTitle}</h1>
        <p class="lead">{m.httpsLead}</p>
      {:else}
        <h1>{m.noWebusbTitle}</h1>
        <p class="lead">{m.noWebusbLead}</p>
      {/if}

      <h2>{m.easiestTitle}</h2>
      <p class="muted">{m.easiestText}</p>

      <h2>{m.cliTitle}</h2>
      <p class="muted">{m.cliText}</p>
      <pre class="cmd">git clone https://github.com/tinkerglass-org/tinkerglass
cd tinkerglass
pnpm install
./tg doctor     # checks this computer's tools and the goggles
./tg adb        # turns on ADB over USB (the goggles on, plugged in)
./tg install    # installs tinkerglass with its default mods</pre>
      <p class="small muted">On Windows use <code>.\tg</code> instead of <code>./tg</code>. <code>tg status</code> shows what is
        installed, and <code>tg logs -f</code> follows the goggles' log. The CLI installs, updates and removes tinkerglass,
        starts and stops the mods and sets their options (<code>tg config</code>); the app in the browser stays the nicer way to
        manage and set up mods. Details: <a href="https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/dev.md">docs/dev.md</a>.</p>
    </div>
  {:else if app.screen === "start" || app.screen === "connecting"}
    <Connect />
  {:else if app.screen === "working"}
    <Working />
  {:else if app.screen === "install"}
    <Install />
  {:else if app.screen === "marketplace"}
    <MarketplaceInstall />
  {:else}
    <Overview />
  {/if}
</section>

{#if app.fwQuestion}<FirmwareDialog />{/if}

<style>
  .page { padding-block: 28px 40px; }
  .unsupported { max-width: 680px; gap: 14px; }
  .lead { font-size: 1.05rem; margin: 0; }
  .unsupported h2 { margin: 14px 0 0; font-size: 1.1rem; }
  .unsupported p { margin: 0; }
  .cmd { margin: 0; padding: 14px 16px; border: 1px solid var(--line); border-radius: 10px; background: var(--surface-2); overflow-x: auto; font-size: 0.9rem; line-height: 1.6; }
  .ico { display: inline-grid; place-items: center; width: 48px; height: 48px; border-radius: 14px; }
  .ico.bad { background: var(--bad-soft); color: var(--bad); }
</style>
