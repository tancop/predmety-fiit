<script lang="ts">
    import data from "$lib/assets/predmety.json";

    // len bakalarske predmety
    const allSubjects = data.filter((it) => it.kod.endsWith("_B"));

    let checked = $state<Record<string, boolean>>({});
    let hovered = $state(0);

    let selected = $state<Record<string, boolean>>({});

    let semester = $state('ZS');

    const subjects = $derived(allSubjects.filter(it => it.semester === semester));

    $effect(() => {
        localStorage.setItem('checked', JSON.stringify(checked));
    });

    $effect(() => {
        localStorage.setItem('selected', JSON.stringify(selected));
    });

    function getClassName(idx: number, kod: string): string {
        let className = "";

        if (checked[kod]) {
            className += "disabled ";
        } else if (selected[kod]) {
            className += "selected ";
        }

        if (idx == hovered) {
            className += "hovered";
        }

        return className;
    }

    function handleFocus(idx: number, kod: string) {
        if (!checked[kod]) {
            hovered = idx;
        }
    }

    function loadFromStorage() {
        let entry = localStorage.getItem('checked');

        if (entry) {
            checked = JSON.parse(entry);
        }

        entry = localStorage.getItem('selected');

        if (entry) {
            selected = JSON.parse(entry);
        }
    }
</script>

<main {@attach loadFromStorage}>
    <h1>Predmety
        <select class="semester" bind:value={semester}>
            <option selected>ZS</option>
            <option>LS</option>
        </select>
    </h1>

    <div class="hbox">
        <table>
            <thead>
                <tr>
                    <th>Ukončené</th>
                    <th>Výber</th>
                </tr>
            </thead>
            <tbody>
                {#each subjects as subject, idx (subject.kod)}
                    <tr
                        class={getClassName(idx, subject.kod)}
                        onmouseover={() => handleFocus(idx, subject.kod)}
                        onfocus={() => handleFocus(idx, subject.kod)}
                    >
                        <td class="checkbox" align="center">
                            <input
                                type="checkbox"
                                bind:checked={checked[subject.kod]}
                            />
                        </td>
                        <td class="checkbox" align="center">
                            <input
                                type="checkbox"
                                bind:checked={selected[subject.kod]}
                            />
                        </td>
                        <td>{subject.kod}</td>
                        <td>{subject.nazov}</td>
                    </tr>
                {/each}
            </tbody>
        </table>

        <div class="display">
            {const sub = $derived(subjects[hovered])}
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

    .semester {
        font-size: inherit;
        font-weight: inherit;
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

    .hovered {
        background-color: hsl(0, 0%, 90%);
    }

    .selected {
        color: hsl(120, 80%, 40%);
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
