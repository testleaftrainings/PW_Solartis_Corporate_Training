# JavaScript Functions for Playwright

> These are the JavaScript function types you should master for
> Playwright automation.

------------------------------------------------------------------------

# 1. Function Declaration ⭐⭐⭐⭐⭐

A reusable function declared using the `function` keyword.

``` javascript
function login(page) {
    console.log("Login Started");
}

login();
```

**Usage** - Reusable methods - Login methods - Utility functions

------------------------------------------------------------------------

# 2. Function Expression ⭐⭐⭐⭐⭐

``` javascript
const login = function(page) {
    console.log("Login");
};

login();
```

**Usage** - Store functions in variables - Dynamic function assignment

------------------------------------------------------------------------

# 3. Arrow Function ⭐⭐⭐⭐⭐

``` javascript
const login = () => {
    console.log("Login");
};
```

**Playwright Example**

``` javascript
test("Login Test", async ({ page }) => {

});
```

**Usage** - Playwright tests - Array methods

------------------------------------------------------------------------

# 4. Anonymous Function ⭐⭐⭐⭐⭐

``` javascript
setTimeout(function () {
    console.log("Executed after 2 seconds");
}, 2000);
```

**Usage** - Timers - Event listeners - Callbacks

------------------------------------------------------------------------

# 5. Callback Function ⭐⭐⭐⭐⭐

``` javascript
function greet(callback) {
    callback();
}

greet(function () {
    console.log("Hello");
});
```

**Usage** - Array methods - Async operations

------------------------------------------------------------------------

# 6. Async Function ⭐⭐⭐⭐⭐

``` javascript
async function login(page) {
    await page.goto("https://example.com");
}
```

**Usage** - Playwright actions - API calls

------------------------------------------------------------------------

# 7. Async Arrow Function ⭐⭐⭐⭐⭐

``` javascript
test("Login Test", async ({ page }) => {

});
```

``` javascript
const login = async (page) => {
    await page.goto("https://example.com");
};
```

**Usage** - Playwright tests - Fixtures - Hooks

------------------------------------------------------------------------

# 8. Higher-Order Functions ⭐⭐⭐⭐

Common methods:

``` javascript
map()
filter()
find()
reduce()
forEach()
```

Example:

``` javascript
const prices = [100, 200, 300];

const discounted = prices.map(price => price - 20);
```

**Usage** - Table validations - Data transformation

------------------------------------------------------------------------

# 9. Nested Function ⭐⭐⭐

``` javascript
function login() {

    function enterCredentials() {
        console.log("Entering credentials");
    }

    enterCredentials();
}
```

**Usage** - Helper methods - Closures

------------------------------------------------------------------------

# 10. Default Parameters ⭐⭐

``` javascript
function search(product = "Mobile") {
    console.log(product);
}
```

**Usage** - Optional parameters

------------------------------------------------------------------------

# 11. Rest Parameters ⭐⭐

``` javascript
function total(...prices) {
    console.log(prices);
}
```

**Usage** - Variable number of arguments

------------------------------------------------------------------------

# Recommended Learning Order

1.  Function Declaration
2.  Function Expression
3.  Arrow Function
4.  Anonymous Function
5.  Callback Function
6.  Async Function
7.  Async Arrow Function
8.  Higher-Order Functions
9.  Default Parameters
10. Rest Parameters
