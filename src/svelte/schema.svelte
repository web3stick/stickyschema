<script lang="ts">
  import Ajv from "ajv";
  // ============================================
  let schema_url = "/schemas/array_of_strings.schema.json";
  let sample_json = `[
  "this",
  "schema",
  "allows",
  "an",
  "array",
  "of",
  "strings"
]`;
  let validation_results = "";
  let file_input: HTMLInputElement;
  // ============================================
  const ajv = new Ajv({ strict: false });
  // ============================================
  // handleFileChange
  function handleFileChange(e: Event) {
    const file = (e.target as HTMLInputElement).files?.[0];
    if (file) {
      file.text().then((text) => {
        sample_json = text;
        file_input.value = "";
      });
    }
  }
  // ============================================
  // validate
  async function validate() {
    try {
      const schemaResponse = await fetch(schema_url);
      const schema = await schemaResponse.json();
      const { $schema, ...userSchema } = schema;
      const validate_fn = ajv.compile(userSchema);
      const json_data = JSON.parse(sample_json);
      const valid = validate_fn(json_data);
      validation_results = valid
        ? "VALID"
        : `INVALID: ${JSON.stringify(validate_fn.errors)}`;
    } catch (e) {
      validation_results = `ERROR: ${e}`;
    }
  }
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
    <input
      type="file"
      accept=".json,application/json"
      bind:this={file_input}
      on:change={handleFileChange}
    />
    <br />
    <textarea>{sample_json}</textarea>
    <br />
    <button on:click={validate}>VALIDATE</button>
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
    width: 500px;
    max-width: 90vw;
    box-sizing: border-box;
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
