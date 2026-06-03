<script lang="ts">
    import data from "$lib/assets/predmety.json";

    // len bakalarske predmety pre zimny
    const subjects = data.filter(
        (it) => it.kod.endsWith("_B") && it.semester === "ZS",
    );

    let checked = $state<Record<number, boolean>>({});
    let selected = $state(0);

    $effect(() => {
        localStorage.setItem('checked', JSON.stringify(checked));
    })

    function getClassName(idx: number): string {
        let className = "";

        if (checked[idx]) {
            className += "disabled ";
        }

        if (idx == selected) {
            className += "selected ";
        }

        return className;
    }

    function handleFocus(idx: number) {
        if (!checked[idx]) {
            selected = idx;
        }
    }

    function loadFromStorage() {
        const entry = localStorage.getItem('checked');

        if (entry) {
            checked = JSON.parse(entry);
        }
    }
</script>

<main {@attach loadFromStorage}>
    <h1>Predmety ZS</h1>

    <div class="hbox">
        <table>
            <tbody>
                {#each subjects as subject, idx (subject.kod)}
                    <tr
                        class={getClassName(idx)}
                        onmouseover={() => handleFocus(idx)}
                        onfocus={() => handleFocus(idx)}
                    >
                        <td class="checkbox">
                            <input
                                type="checkbox"
                                bind:checked={checked[idx]}
                            />
                        </td>
                        <td>{subject.kod}</td>
                        <td>{subject.nazov}</td>
                    </tr>
                {/each}
            </tbody>
        </table>

        <div class="display">
            {const sub = $derived(subjects[selected])}
            <h2>{sub.kod}</h2>
            <p>{sub.nazov}</p>
            <p>{sub.garantuje}</p>

            <h3>Cieľ predmetu</h3>
            <p>{sub.ciel_predmetu}</p>

            <h3>Priebežné hodnotenie</h3>
            <p>{sub.hodnotenie.priebezne}</p>

            <h3>Záverečné hodnotenie</h3>
            <p>{sub.hodnotenie.zaverecne}</p>
        </div>
    </div>
</main>

<style>
    :root {
        font-family:
            system-ui,
            -apple-system,
            BlinkMacSystemFont,
            "Segoe UI",
            sans-serif;
    }

    main {
        margin: 0;
        display: flex;
        flex-direction: column;
        width: 100%;
    }

    .hbox {
        display: flex;

        & > * {
            width: 50%;
        }
    }

    table {
        display: block;
        height: 80dvh;
        overflow-y: scroll;
    }

    .checkbox {
        justify-content: center;
        align-items: center;

        & > input {
            --check-size: 1.5rem;
            width: var(--check-size);
            height: var(--check-size);
        }
    }

    .disabled {
        color: hsl(0, 0%, 40%);
        text-decoration: line-through;
    }

    .selected {
        background-color: hsl(0, 0%, 90%);
    }

    .display {
        height: 80dvh;
        overflow-y: scroll;

        display: flex;
        flex-direction: column;
        gap: 0.75rem;

        & > * {
            margin: 0;
        }
    }
</style>
