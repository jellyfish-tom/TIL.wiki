SessionStorage, LocalStorage and Cookies all are used to store data on the client side. 
Each one has its own storage and expiration limit. 

### 1. LocalStorage
- localStorage stores data forever in the browser
- localStorage is preserved on client side only

### 2. SessionStorage
- sessionStorage expires when the browser closes (not the tab)
- sessionStorage is preserved on client side only

### 3. Cookie
- cookie stores data that has to be sent back to the server with subsequent requests.
- cookie expiration time is configurable.
- cookie is sent to/from server in header of HTML request.