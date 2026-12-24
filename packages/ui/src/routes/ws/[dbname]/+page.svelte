<script>
  /** @type {{ data: import('./$types').PageData }} */
  let { data } = $props();
  let customUIPages = $state({
    sample: {
      component: Sample,
      title: "Sample Page",
    },
  });
  let custom_app_editors = $state([])
  import { onMount } from "svelte";
  import Workspace from "#lib/ui/Workspace.svelte";
  import Sample from "#lib/pages/Sample.svelte";
  import { browser } from "$app/env";
  import * as PouchDB from "#lib/db/pouchdb.min.js";
  import * as PouchDBFind from "#lib/db/pouchdb.find.js";

  let loaded = $state(false);
  let PouchDBState = $state(null);

  onMount(async () => {
    if (browser) {
      //const { PouchDB } = await import("pouchdb-browser");
      //console.log(window.PouchDB)
      PouchDBState = window.PouchDB;
      custom_app_editors = []

      loaded = true;
    }
  });

  let settings = {
    initial_pages: ["home"],
    app_library : []
  };
</script>

<!-- <h1>Workspace for database {data.name}</h1> -->
{#if loaded}
  <Workspace db={data} {settings} PouchDB={PouchDBState} uiComponents={customUIPages} {custom_app_editors}  />
{/if}

<!-- {JSON.stringify(data,null,2)} -->
