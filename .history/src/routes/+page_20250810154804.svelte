<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

<div class="print:hidden bg-red-500 m-auto px-3 py-2">Don't Print me</div>

<style>
	/* @media print {
        .print\:hidden {
            display: none;
        }
    } */

    .print\:hidden {
        @media print {
            display: none;
        }
    }

	/* @media print {
		/* fix Safari's print:hidden not work problem */
		.print\:hidden {
			display: none;
		}
	} */
</style>
