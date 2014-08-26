Variables are lexically scoped at function level, and this does not depend on order (forward declaration is not necessary): if a variable is declared inside a function (at any point, in any block), then inside the function, the name will resolve to that variable. However, the variable value is undefined until it is initialized, and forward reference is not possible.This is referred to as hoisting. Thus a var x = 1 statement in the middle of the function is equivalent to a var x declaration statement at the top of the function, and an x = 1 assignment statement at that point in the middle of the function – only the declaration is hoisted, not the assignment.

When JavaScript tries to resolve an identifier, it looks in the local function scope. If this identifier is not found, it looks in the outer function that declared the local one, and so on along the scope chain until it reaches the global scope where global variables reside. If it is still not found, JavaScript will raise a ReferenceError exception.

When assigning a variable, JavaScript goes through exactly the same process to retrieve the variable with its identifier, except that if it is not found in the global scope, it will create the "variable" as a property of the global object. As a consequence, a variable never declared will be global if assigned. Declaring a variable (with the keyword var) in the global code (i.e. outside of any function body), assigning a never declared identifier or adding a property to the global object (usually window) will also create a new global variable.

**Examples**

The following code produces a dialog with output undefined, as the local variable declaration is hoisted, shadowing the global variable, but the initialization is not, so the variable is undefined when used.

<div dir="ltr" class="mw-geshi mw-code mw-content-ltr">
<div class="javascript source-javascript">
<pre class="de1">a <span class="sy0">=</span> <span class="nu0">1</span><span class="sy0">;</span>
<span class="kw1">function</span> f<span class="br0">(</span><span class="br0">)</span> <span class="br0">{</span>
    alert<span class="br0">(</span>a<span class="br0">)</span><span class="sy0">;</span>
    <span class="kw1">var</span> a <span class="sy0">=</span> <span class="nu0">2</span><span class="sy0">;</span>
<span class="br0">}</span>
f<span class="br0">(</span><span class="br0">)</span><span class="sy0">;</span>
</pre></div>
</div>

An example, how the scoping works with functions:

<pre class="de1"><span class="kw1">function</span> newCounter<span class="br0">(</span><span class="br0">)</span> <span class="br0">{</span>
    <span class="co1">// return a counter that is incremented on call (starting at 0)</span>
    <span class="co1">// and which returns its new value</span>
    <span class="kw1">var</span> a <span class="sy0">=</span> <span class="nu0">0</span><span class="sy0">;</span>
    <span class="kw1">var</span> b <span class="sy0">=</span> <span class="kw1">function</span><span class="br0">(</span><span class="br0">)</span> <span class="br0">{</span> a<span class="sy0">++;</span> <span class="kw1">return</span> a<span class="sy0">;</span> <span class="br0">}</span><span class="sy0">;</span>
    <span class="kw1">return</span> b<span class="sy0">;</span>
<span class="br0">}</span>
 
c <span class="sy0">=</span> newCounter<span class="br0">(</span><span class="br0">)</span><span class="sy0">;</span>
alert<span class="br0">(</span>c<span class="br0">(</span><span class="br0">)</span> <span class="sy0">+</span> <span class="st0">' '</span> <span class="sy0">+</span> c<span class="br0">(</span><span class="br0">)</span><span class="br0">)</span><span class="sy0">;</span>  <span class="co1">// outputs "1 2"</span>
</pre>


A more complex example to the difference of global and local variables:

<div dir="ltr" class="mw-geshi mw-code mw-content-ltr">
<div class="javascript source-javascript"><pre class="de1"><span class="kw1">var</span> x <span class="sy0">=</span> <span class="nu0">0</span><span class="sy0">;</span> <span class="co1">// A global variable, because it is not in any function</span><br>
<br>
<span class="kw1">function</span> f<span class="br0">(</span><span class="br0">)</span> <span class="br0">{</span>
&nbsp; <span class="kw1">var</span> z <span class="sy0">=</span> <span class="st0">'foxes'</span><span class="sy0">,</span> r <span class="sy0">=</span> <span class="st0">'birds'</span><span class="sy0">;</span> <span class="co1">// 2 local variables</span>
&nbsp; m <span class="sy0">=</span> <span class="st0">'fish'</span><span class="sy0">;</span> <span class="co1">// global because it wasn't declared anywhere before</span><br>
&nbsp; <span class="kw1">function</span> child<span class="br0">(</span><span class="br0">)</span> <span class="br0">{</span>
&nbsp; &nbsp; &nbsp;<span class="kw1">var</span> r <span class="sy0">=</span> <span class="st0">'monkeys'</span><span class="sy0">;</span> <span class="co1">// This variable is local and does not affect the "birds" r of the parent function.</span>
&nbsp; &nbsp; &nbsp;z <span class="sy0">=</span> <span class="st0">'penguins'</span><span class="sy0">;</span> <span class="co1">// The child function is able to access the variables of the parent function, this is called closure.</span>
&nbsp; <span class="br0">}</span><br>
&nbsp; twenty <span class="sy0">=</span> <span class="nu0">20</span><span class="sy0">;</span> <span class="co1">// This variable is declared on the next line, but usable anywhere in the function, even before, as here</span>
&nbsp; <span class="kw1">var</span> twenty<span class="sy0">;</span>
&nbsp; child<span class="br0">(</span><span class="br0">)</span><span class="sy0">;</span>
&nbsp; <span class="kw1">return</span> x<span class="sy0">;</span> <span class="co1">// We can use x here because it is global</span>
<span class="br0">}</span><br>
f<span class="br0">(</span><span class="br0">)</span><span class="sy0">;</span>
alert<span class="br0">(</span>z<span class="br0">)</span><span class="sy0">;</span> <span class="co1">// This line will raise a ReferenceError exception because the value of z is no longer available</span></pre></div>
</div>