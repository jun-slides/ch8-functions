---
layout: quote
---

# Quick Reference: Functions

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Define function</td><td><code>def my_function():</code></td></tr>
    <tr v-click><td>With parameters</td><td><code>def greet(name):</code></td></tr>
    <tr v-click><td>With default param</td><td><code>def greet(name="friend"):</code></td></tr>
    <tr v-click><td>Return value</td><td><code>return result</code></td></tr>
    <tr v-click><td>Return multiple</td><td><code>return a, b</code></td></tr>
    <tr v-click><td>Call function</td><td><code>my_function()</code></td></tr>
    <tr v-click><td>Call with args</td><td><code>greet("Alice")</code></td></tr>
    <tr v-click><td>Keyword arguments</td><td><code>greet(name="Alice")</code></td></tr>
    <tr v-click><td>Store result</td><td><code>result = add(5, 3)</code></td></tr>
    <tr v-click><td>Unpack multiple returns</td><td><code>a, b = get_both()</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Importing

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Import a module</td><td><code>import my_tools</code></td></tr>
    <tr v-click><td>Use something from it</td><td><code>my_tools.greet("Alice")</code></td></tr>
    <tr v-click><td>Import with an alias</td><td><code>import my_tools as mt</code></td></tr>
    <tr v-click><td>Import specific names</td><td><code>from my_tools import double, percentage</code></td></tr>
    <tr v-click><td>Import everything</td><td><code>from my_tools import *</code></td></tr>
  </tbody>
</table>
