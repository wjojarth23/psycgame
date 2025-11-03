<script lang="ts">
  import { onMount } from 'svelte';
  
  let canvas: HTMLCanvasElement;
  
  onMount(() => {
    const ctx = canvas.getContext('2d')!;
    
    // Create grass texture (128x128)
    canvas.width = 128;
    canvas.height = 128;
    
    // Base grass color
    const gradient = ctx.createLinearGradient(0, 0, 128, 128);
    gradient.addColorStop(0, '#5a9e4d');
    gradient.addColorStop(0.5, '#4d8c41');
    gradient.addColorStop(1, '#3d7a33');
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, 128, 128);
    
    // Add grass blades variation
    for (let i = 0; i < 800; i++) {
      const x = Math.random() * 128;
      const y = Math.random() * 128;
      const size = Math.random() * 2 + 1;
      
      ctx.fillStyle = `rgba(${80 + Math.random() * 40}, ${140 + Math.random() * 40}, ${60 + Math.random() * 30}, ${0.3 + Math.random() * 0.3})`;
      ctx.fillRect(x, y, size, size);
    }
    
    // Download
    canvas.toBlob((blob) => {
      if (blob) {
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'grass.png';
        a.click();
        URL.revokeObjectURL(url);
      }
    });
  });
</script>

<canvas bind:this={canvas} style="display: none;"></canvas>
<p>Generating grass texture...</p>
