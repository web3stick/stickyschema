<script lang="ts">
  import Ajv from "ajv";
  // ============================================
  let schema_text = `{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Array of Strings",
  "type": "array",
  "items": { "type": "string" }
}`;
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
  let json_file_input: HTMLInputElement;
  let schema_file_input: HTMLInputElement;
  // ============================================
  const ajv = new Ajv({ strict: false });
  // ============================================
  // handleSchemaFileChange
  function handleSchemaFileChange(e: Event) {
    const file = (e.target as HTMLInputElement).files?.[0];
    if (file) {
      file.text().then((text) => {
        schema_text = text;
        schema_file_input.value = "";
      });
    }
  }
  // ============================================
  // handleJsonFileChange
  function handleJsonFileChange(e: Event) {
    const file = (e.target as HTMLInputElement).files?.[0];
    if (file) {
      file.text().then((text) => {
        sample_json = text;
        json_file_input.value = "";
      });
    }
  }
  // ============================================
  // validate
  function validate() {
    try {
      const schema = JSON.parse(schema_text);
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
    <textarea bind:value={schema_text}></textarea>
    <br />
    <input
      type="file"
      accept=".json,application/json"
      bind:this={schema_file_input}
      on:change={handleSchemaFileChange}
    />
    <br />
    <b>json:</b>
    <br />
    <textarea>{sample_json}</textarea>
    <br />
    <input
      type="file"
      accept=".json,application/json"
      bind:this={json_file_input}
      on:change={handleJsonFileChange}
    />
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
    height: 200px;
  }
</style>
