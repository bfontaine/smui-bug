<script lang="ts">
  import Select, { Option } from '@smui/select';

  let value = 'one';
</script>

<div class="page">

  <Select bind:value={value} label="Simple select">
    <Option value="one">Option one</Option>
    <Option value="two">Option two</Option>
  </Select>

  <a href="/second">Go to second page</a>
</div>
