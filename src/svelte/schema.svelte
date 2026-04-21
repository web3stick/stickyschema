<script lang="ts">
  let schema_url =
    "https://stickyschemas.near.page/array/array_of_strings.schema.json";
  let sample_json = [
    "this",
    "schema",
    "allows",
    "an",
    "array",
    "of",
    "strings",
  ];
  let validation_results = ""
</script>

<!-- ============================================ -->
<!-- ============================================ -->

<!-- SECTION_SCHEMA -->
<!-- section_schema -->
<section>
  <p>validate your json</p>
  <div>
    <b>schema:</b>
    <br />
    <input bind:value={schema_url} type="text" />
    <br />
    <b>json:</b>
    <br />
    <input type="file" />
    <br />
    <textarea>{sample_json}</textarea>
    <br />
    <button>VALIDATE</button>
    <br />
    <p class="validation_results_p">{validation_results}</p>
  </div>
</section>

<!-- ============================================ -->
<!-- ============================================ -->

<style>
  div {
    text-align: left;
  }
  .validation_results_p {
    text-align: center;
  }
  input,
  textarea,
  button {
    width: 500px;
    max-width: 90vw;
    box-sizing: border-box;
    font-size: 20px;
  }
  textarea {
    resize: vertical;
  }
</style>
