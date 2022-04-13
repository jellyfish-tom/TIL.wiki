<section class="ibpage-article-header" id="how-to-use-react-native-asyncstorage">
          <h3>23. Explain Async Storage in React Native and also define when to use it and when to not?</h3>
          <article class="ibpage-article">
            <ul>
<li>Async Storage is the React Native equivalent of Local Storage from the web.</li>
<li>Async Storage is a community-maintained module for React Native that provides an asynchronous, unencrypted, key-value store. Async Storage is not shared between apps: every app has its own sandbox environment and has no access to data from other apps.</li>
</ul><figure class="table"><table>
<thead><tr>
<th>DO USE ASYNC STORAGE WHEN..</th>
<th>DON'T USE ASYNC STORAGE FOR..</th>
</tr></thead>
<tbody>
<tr>
<td>Persisting non-sensitive data across app runs</td>
<td>Token storage</td>
</tr>
<tr>
<td>Persisting Redux state</td>
<td>Secrets</td>
</tr>
<tr>
<td>Persisting GraphQL state</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>Storing global app-wide variables</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table></figure>
          </article>
        </section>