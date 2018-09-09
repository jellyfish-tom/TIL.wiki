```javascript
function fizzbuzz() {
   for(var i = 0; i <= 100; i++){ 
      if(i % 3 === 0 && i % 5 === 0) {
        console.log(i, "fizzbuzz") // printing i value just to see that it works properly
      }
      else if(i % 3 === 0) {
        console.log(i, "fizz")
      }
      else if(i % 5 === 0) {
        console.log(i, "buzz")
      }
   }
}
```