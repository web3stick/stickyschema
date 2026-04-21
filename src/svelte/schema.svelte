<script lang="ts"></script>

<!-- ============================================ -->
<!-- ============================================ -->

<!-- SECTION_SCHEMA -->
<!-- section_schema -->
<section>
  <p>validate your json</p>
  <div>
    <b>schema:</b>
    <br />
    <input type="text" />
    <br />
    <b>json:</b>
    <br />
    <input type="file" />
    <br />
    <textarea></textarea>
    <br />
    <button>VALIDATE</button>
    <br />
    <p class="validation_results"></p>
  </div>
</section>

<!-- ============================================ -->
<!-- ============================================ -->

<style>
  div {
    text-align: left;
  }
  .validation_results {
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
