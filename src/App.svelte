<script>
    import { onMount } from "svelte";

    let text = [];
    let inputDiv;

    function randColor() {
        const h = Math.floor(Math.random() * 360);
        return `hsl(${h}, 80%, 50%)`;
    }

    function handleKeydown(e) {
        if (e.key === "Backspace") {
            text = text.slice(0, -1);
        } else if (e.key.length === 1) {
            text = [...text, { ch: e.key, color: randColor(), id: Math.random() }];
        }
    }

    onMount(() => {
        inputDiv.focus();
    });
</script>

<div
        bind:this={inputDiv}
        tabindex="0"
        role="textbox"
        aria-label="Type here"
        class="input-area"
        on:keydown={handleKeydown}>
    {#each text as t (t.id)}
    <span class="fly-in" style="color:{t.color}">
        {t.ch === " " ? "\u00A0" : t.ch}
    </span>
    {/each}
    <span class="cursor">|</span>
</div>

<style>
    :global(body) {
        margin: 0;
        height: 100vh;
        background: #333;
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 3rem;
        font-family: monospace;
        color: white;
    }

    .input-area {
        outline: none;
    }

    @keyframes flyRight {
        0% { transform: translateX(50px); opacity: 0; }
        100% { transform: translateX(0); opacity: 1; }
    }

    .fly-in {
        display: inline-block;
        animation: flyRight 0.5s ease forwards;
    }

    @keyframes blink {
        0%, 50% { opacity: 1; }
        51%, 100% { opacity: 0; }
    }

    .cursor {
        display: inline-block;
        width: 1ch;
        animation: blink 1s step-start infinite;
    }
</style>
