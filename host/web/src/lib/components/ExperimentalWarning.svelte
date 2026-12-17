<script lang="ts">
  import { i18n } from "#web/i18n.svelte.ts";
  import Icon from "./Icon.svelte";

  const m = $derived(i18n.m.expWarning);
</script>

<div class="note warn" data-testid="experimental-warning">
  <Icon name="alert" />
  <strong>{m.title}</strong>
  <span>{m.body}</span>
</div>
