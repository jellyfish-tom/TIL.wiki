
<table class="table-responsive table mt-20">
<thead>
<tr>
<th>Controlled Components</th>
<th>Uncontrolled Components</th>
</tr>
</thead>
<tbody>
<tr>
<td>A controlled component is one that is bound to a value, and the changes inside it will be handled in code by using event-based callbacks.</td>
<td>This is similar to the traditional HTML form inputs, but, here, the form data is handled by the DOM itself.</td>
</tr>
<tr>
<td>It does not maintain its internal state.</td>
<td>It maintains its internal states.</td>
</tr>
<tr>
<td>Data is controlled by the parent component.</td>
<td>Here, the data is controlled by the DOM itself.</td>
</tr>
<tr>
<td>It accepts the current value as a prop.</td>
<td>A ref is used for their current values.</td>
</tr>
<tr>
<td>Has much efficient control over the form elements and data.</td>
<td>Has less control over the form elements and the data.</td>
</tr>
</tbody>
</table>