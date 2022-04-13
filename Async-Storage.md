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


AsyncStorage is an 
- unencrypted, 
- asynchronous,
- persistent,
- key-value 

storage system that can be accessed globally on the app.
On iOS, AsyncStorage is backed by native code that stores small values in a serialized dictionary and larger values in separate files. On Android, AsyncStorage will use either RocksDB or SQLite based on availability. AsyncStorage supports only 6 MB on Android and a limitless amount of data on iOS. If you are aiming to build a cross-platform app, **6MB is the limit.**
The JavaScript code acts as an interface and provides clean promise-based API methods, Error objects, and non-multi functions.

**The ideal place to store common data of user, app-logic and others.**

