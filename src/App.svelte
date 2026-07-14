<script lang="ts">
  import { onMount } from 'svelte';

  let xPpi = 96;
  let yPpi = 96;
  let dpr = 1;
  let copied = false;

  onMount(() => { dpr = window.devicePixelRatio || 1; });

  const tickSize = (unit: 'in' | 'mm', ppi: number) => unit === 'in' ? ppi / 16 : ppi / 25.4;
  const majorSize = (unit: 'in' | 'mm', ppi: number) => unit === 'in' ? ppi : ppi / 2.54;

  function ticks(unit: 'in' | 'mm', count: number) {
    const subdivisions = unit === 'in' ? 16 : 10;
    return Array.from({ length: count * subdivisions + 1 }, (_, i) => ({
      i,
      label: i % subdivisions === 0 ? String(i / subdivisions) : '',
      level: i % subdivisions === 0 ? 3 : i % (subdivisions / 2) === 0 ? 2 : i % (unit === 'in' ? 4 : 1) === 0 ? 1 : 0
    }));
  }

  async function copyConstants() {
    const value = JSON.stringify({ xPixelsPerInch: +xPpi.toFixed(3), yPixelsPerInch: +yPpi.toFixed(3), xPixelsPerMm: +(xPpi / 25.4).toFixed(4), yPixelsPerMm: +(yPpi / 25.4).toFixed(4) }, null, 2);
    await navigator.clipboard.writeText(value);
    copied = true;
    setTimeout(() => copied = false, 1600);
  }
</script>

<svelte:head><meta name="description" content="Calibrate CSS pixels against a physical ruler." /></svelte:head>

<main>
  <header>
    <div class="eyebrow">Display utility</div>
    <h1>Screen calibration</h1>
    <p>Place a physical ruler against the guides. Adjust each axis until the marks line up.</p>
  </header>

  <section class="calibration glass-panel">
    <div class="corner"><span>0</span></div>
    <div class="horizontal inch" style:--step={`${tickSize('in', xPpi)}px`} style:--major={`${majorSize('in', xPpi)}px`}>
      {#each ticks('in', 12) as tick}<div class="tick l{tick.level}" style:left={`${tick.i * tickSize('in', xPpi)}px`}><span>{tick.label}</span></div>{/each}
      <b>inches · X</b>
    </div>
    <div class="horizontal mm" style:--step={`${tickSize('mm', xPpi)}px`}>
      {#each ticks('mm', 30) as tick}<div class="tick l{tick.level}" style:left={`${tick.i * tickSize('mm', xPpi)}px`}><span>{tick.label ? Number(tick.label) * 10 : ''}</span></div>{/each}
      <b>millimeters · X</b>
    </div>
    <div class="vertical inch" style:--step={`${tickSize('in', yPpi)}px`}>
      {#each ticks('in', 8) as tick}<div class="tick l{tick.level}" style:top={`${tick.i * tickSize('in', yPpi)}px`}><span>{tick.label}</span></div>{/each}
      <b>inches · Y</b>
    </div>
    <div class="vertical mm" style:--step={`${tickSize('mm', yPpi)}px`}>
      {#each ticks('mm', 20) as tick}<div class="tick l{tick.level}" style:top={`${tick.i * tickSize('mm', yPpi)}px`}><span>{tick.label ? Number(tick.label) * 10 : ''}</span></div>{/each}
      <b>millimeters · Y</b>
    </div>
    <div class="field"><div class="crosshair"></div><p>Use the long edges of the rulers for alignment.</p></div>
  </section>

  <section class="controls glass-panel">
    <div class="control">
      <div class="control-head"><label for="x">Horizontal scale</label><div class="number-field"><input aria-label="Horizontal pixels per inch" type="number" min="50" max="200" step="0.01" bind:value={xPpi} /><span>px/in</span></div></div>
      <input id="x" type="range" min="50" max="200" step="0.01" bind:value={xPpi} />
      <div class="fine"><button on:click={() => xPpi -= .1}>−</button><span>{(xPpi / 25.4).toFixed(4)} px/mm</span><button on:click={() => xPpi += .1}>+</button></div>
    </div>
    <div class="control">
      <div class="control-head"><label for="y">Vertical scale</label><div class="number-field"><input aria-label="Vertical pixels per inch" type="number" min="50" max="200" step="0.01" bind:value={yPpi} /><span>px/in</span></div></div>
      <input id="y" type="range" min="50" max="200" step="0.01" bind:value={yPpi} />
      <div class="fine"><button on:click={() => yPpi -= .1}>−</button><span>{(yPpi / 25.4).toFixed(4)} px/mm</span><button on:click={() => yPpi += .1}>+</button></div>
    </div>
    <div class="actions">
      <button class="reset" on:click={() => { xPpi = 96; yPpi = 96; }}>Reset to CSS default</button>
      <button class="copy" on:click={copyConstants}>{copied ? 'Copied!' : 'Copy constants'}</button>
    </div>
    <p class="device">Browser estimate: 96 CSS px/in · Device pixel ratio: {dpr.toFixed(2)} · Approx. physical pixels/in: X {(xPpi * dpr).toFixed(2)}, Y {(yPpi * dpr).toFixed(2)}</p>
  </section>
</main>
