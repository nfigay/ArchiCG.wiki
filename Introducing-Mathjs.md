
# Introduction

One of the key principles behind ArchiCG is openness: enabling semantic cartography with nothing more than a web browser — no installation, no locked formats, just intuitive modeling on the web.

But this openness comes with a tradeoff: JavaScript’s weak typing. While it allows flexibility, it falls short when we need strongly typed, calculable data to power more advanced graph-based reasoning.

What if each node or edge in a graph could carry:
 a unit-aware quantity (9.81 m/s²)
 an exact fraction or high-precision decimal
 a complex number for modeling signal flow
 a symbolic expression or equation?

These rich data types are essential for enabling propagation, constraint solving, and algorithmic exploration directly within the graph — not just visual semantics, but live computation.

This is where math.js comes into play. It offers a rich type system for JavaScript — including Unit, Fraction, BigNumber, Complex, and symbolic math — and could be a key building block for typed, reactive graph decoration inside ArchiCG.

📌 As part of the ArchiCG initiative, we’re considering how to:
Decorate graph elements with strongly typed data
Apply live, user-defined algorithms and propagation rules
Keep everything web-native, open, and modular

💬 This direction could open powerful use cases for modelers, system engineers, and researchers working on collaborative design, simulation, or digital twins — all from within a web browser.
We’re exploring this — and would love to hear from others who see the potential here.

<article class="text-token-text-primary w-full" dir="auto" data-testid="conversation-turn-16" data-scroll-anchor="false"><div class="text-base my-auto mx-auto py-5 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto flex max-w-(--thread-content-max-width) flex-1 text-base gap-4 md:gap-5 lg:gap-6 group/turn-messages focus-visible:outline-hidden" tabindex="-1"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="relative flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="f3a347c1-e9d2-41f4-bfc5-d533d18dc0fd" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words light"><p data-start="0" data-end="356" class="">JavaScript’s <strong data-start="13" data-end="28">weak typing</strong> can lead to subtle bugs, especially when building a system involving <strong data-start="98" data-end="125">calculation propagation</strong> across a graph with user-defined variables and formulas. For your case, where <strong data-start="204" data-end="265">precision, type safety, and correct expression evaluation</strong> are critical, it's important to layer in tools that handle <strong data-start="325" data-end="346">richer data types</strong> properly.</p>
<p data-start="358" data-end="448" class="">Here’s how you can address that, and what <code data-start="400" data-end="409">math.js</code> and <code data-start="414" data-end="426">formula.js</code> offer in this regard:</p>
<hr data-start="450" data-end="453" class="">
<h2 data-start="455" data-end="509" class="">🧠 Understanding the Problem with Weak Typing in JS</h2>
<p data-start="511" data-end="569" class="">JavaScript automatically coerces types in many operations:</p>
<pre class="overflow-visible!" data-start="571" data-end="647"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copier"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copier</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Modifier</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-string">'5'</span></span><span> + </span><span><span class="hljs-number">1</span></span><span>    </span><span><span class="hljs-comment">// "51"</span></span><span>
</span><span><span class="hljs-string">'5'</span></span><span> - </span><span><span class="hljs-number">1</span></span><span>    </span><span><span class="hljs-comment">// 4</span></span><span>
</span><span><span class="hljs-literal">true</span></span><span> + </span><span><span class="hljs-number">1</span></span><span>   </span><span><span class="hljs-comment">// 2</span></span><span>
</span><span><span class="hljs-literal">null</span></span><span> + </span><span><span class="hljs-number">1</span></span><span>   </span><span><span class="hljs-comment">// 1</span></span><span>
</span></span></code></div></div></pre>
<p data-start="649" data-end="760" class="">This behavior is dangerous when dealing with dynamically entered formulas or propagation logic. You’ll want to:</p>
<ul data-start="761" data-end="924">
<li data-start="761" data-end="791" class="">
<p data-start="763" data-end="791" class="">Prevent unintended coercion.</p>
</li>
<li data-start="792" data-end="875" class="">
<p data-start="794" data-end="875" class="">Handle <strong data-start="801" data-end="810">units</strong>, <strong data-start="812" data-end="821">dates</strong>, <strong data-start="823" data-end="842">complex numbers</strong>, etc., explicitly and correctly.</p>
</li>
<li data-start="876" data-end="924" class="">
<p data-start="878" data-end="924" class="">Enable <strong data-start="885" data-end="904">data validation</strong> before computation.</p>
</li>
</ul>
<hr data-start="926" data-end="929" class="">
<h2 data-start="931" data-end="983" class="">✅ Solution 1: Using <code data-start="954" data-end="963">math.js</code> for Rich Data Types</h2>
<p data-start="985" data-end="1104" class=""><a data-start="985" data-end="1019" rel="noopener" target="_new" class="" href="https://mathjs.org/"><strong data-start="986" data-end="997">Math.js</strong></a> is <strong data-start="1023" data-end="1052">strongly typed internally</strong>, even though JavaScript itself is not. It supports:</p>
<ul data-start="1106" data-end="1279">
<li data-start="1106" data-end="1139" class="">
<p data-start="1108" data-end="1139" class=""><strong data-start="1108" data-end="1117">Units</strong> (<code data-start="1119" data-end="1138">'5 cm' + '3 inch'</code>)</p>
</li>
<li data-start="1140" data-end="1182" class="">
<p data-start="1142" data-end="1182" class=""><strong data-start="1142" data-end="1156">BigNumbers</strong> (high-precision decimals)</p>
</li>
<li data-start="1183" data-end="1204" class="">
<p data-start="1185" data-end="1204" class=""><strong data-start="1185" data-end="1204">Complex numbers</strong></p>
</li>
<li data-start="1205" data-end="1230" class="">
<p data-start="1207" data-end="1230" class=""><strong data-start="1207" data-end="1230">Matrices and arrays</strong></p>
</li>
<li data-start="1231" data-end="1254" class="">
<p data-start="1233" data-end="1254" class=""><strong data-start="1233" data-end="1254">Dates &amp; durations</strong></p>
</li>
<li data-start="1255" data-end="1279" class="">
<p data-start="1257" data-end="1279" class=""><strong data-start="1257" data-end="1279">Symbolic variables</strong></p>
</li>
</ul>
<h3 data-start="1281" data-end="1308" class="">Example: Handling Units</h3>
<pre class="overflow-visible!" data-start="1310" data-end="1491"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copier"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copier</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Modifier</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">const</span></span><span> math = </span><span><span class="hljs-built_in">require</span></span><span>(</span><span><span class="hljs-string">'mathjs'</span></span><span>);

</span><span><span class="hljs-keyword">const</span></span><span> a = math.</span><span><span class="hljs-title function_">unit</span></span><span>(</span><span><span class="hljs-string">'5 cm'</span></span><span>);
</span><span><span class="hljs-keyword">const</span></span><span> b = math.</span><span><span class="hljs-title function_">unit</span></span><span>(</span><span><span class="hljs-string">'3 inch'</span></span><span>);

</span><span><span class="hljs-keyword">const</span></span><span> result = math.</span><span><span class="hljs-title function_">add</span></span><span>(a, b); 
</span><span><span class="hljs-variable language_">console</span></span><span>.</span><span><span class="hljs-title function_">log</span></span><span>(result.</span><span><span class="hljs-title function_">toString</span></span><span>()); </span><span><span class="hljs-comment">// '12.62 cm'</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1493" data-end="1528" class="">Example: High-Precision Numbers</h3>
<pre class="overflow-visible!" data-start="1530" data-end="1668"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copier"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copier</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Modifier</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">const</span></span><span> a = math.</span><span><span class="hljs-title function_">bignumber</span></span><span>(</span><span><span class="hljs-string">'0.1'</span></span><span>);
</span><span><span class="hljs-keyword">const</span></span><span> b = math.</span><span><span class="hljs-title function_">bignumber</span></span><span>(</span><span><span class="hljs-string">'0.2'</span></span><span>);
</span><span><span class="hljs-keyword">const</span></span><span> c = math.</span><span><span class="hljs-title function_">add</span></span><span>(a, b);

</span><span><span class="hljs-variable language_">console</span></span><span>.</span><span><span class="hljs-title function_">log</span></span><span>(c.</span><span><span class="hljs-title function_">toString</span></span><span>()); </span><span><span class="hljs-comment">// '0.3'</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1670" data-end="1716" class="">Summary of Rich Type Support in <code data-start="1706" data-end="1715">math.js</code>:</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Type | Supported? | Notes
-- | -- | --
Units | ✅ | Auto-conversion (e.g. cm ↔ inch)
BigNumbers | ✅ | Arbitrary precision arithmetic
Complex nums | ✅ | 2 + 3i etc.
Fractions | ✅ | math.fraction(1, 3)
Booleans | ✅ | Useful for conditional logic
Dates/Times | ✅ | math.evaluate('now')

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="3421" data-end="3424" class="">
<h2 data-start="3426" data-end="3438" class="">✅ Summary</h2>
<p data-start="3440" data-end="3465" class="">With this model, you can:</p>
<ul data-start="3466" data-end="3677">
<li data-start="3466" data-end="3521" class="">
<p data-start="3468" data-end="3521" class="">Store diverse mathematical types in a Cytoscape graph</p>
</li>
<li data-start="3522" data-end="3560" class="">
<p data-start="3524" data-end="3560" class="">Serialize/deserialize with <code data-start="3551" data-end="3560">math.js</code></p>
</li>
<li data-start="3561" data-end="3612" class="">
<p data-start="3563" data-end="3612" class="">Dynamically apply operations based on graph edges</p>
</li>
<li data-start="3613" data-end="3677" class="">
<p data-start="3615" data-end="3677" class="">Extend easily with user-defined logic or expression evaluation</p></li></ul></div></div></div></div></div></div></div></div></article>JavaScript’s weak typing can lead to subtle bugs, especially when building a system involving calculation propagation across a graph with user-defined variables and formulas. For your case, where precision, type safety, and correct expression evaluation are critical, it's important to layer in tools that handle richer data types properly.

Here’s how you can address that, and what math.js and formula.js offer in this regard:

🧠 Understanding the Problem with Weak Typing in JS
JavaScript automatically coerces types in many operations:

js
Copier
Modifier
'5' + 1    // "51"
'5' - 1    // 4
true + 1   // 2
null + 1   // 1
This behavior is dangerous when dealing with dynamically entered formulas or propagation logic. You’ll want to:

Prevent unintended coercion.

Handle units, dates, complex numbers, etc., explicitly and correctly.

Enable data validation before computation.

✅ Solution 1: Using math.js for Rich Data Types
[Math.js](https://mathjs.org/) is strongly typed internally, even though JavaScript itself is not. It supports:

Units ('5 cm' + '3 inch')

BigNumbers (high-precision decimals)

Complex numbers

Matrices and arrays

Dates & durations

Symbolic variables

Example: Handling Units
js
Copier
Modifier
const math = require('mathjs');

const a = math.unit('5 cm');
const b = math.unit('3 inch');

const result = math.add(a, b); 
console.log(result.toString()); // '12.62 cm'
Example: High-Precision Numbers
js
Copier
Modifier
const a = math.bignumber('0.1');
const b = math.bignumber('0.2');
const c = math.add(a, b);

console.log(c.toString()); // '0.3'
Summary of Rich Type Support in math.js:
Type	Supported?	Notes
Units	✅	Auto-conversion (e.g. cm ↔ inch)
BigNumbers	✅	Arbitrary precision arithmetic
Complex nums	✅	2 + 3i etc.
Fractions	✅	math.fraction(1, 3)
Booleans	✅	Useful for conditional logic
Dates/Times	✅	math.evaluate('now')

So yes — math.js gives you a full spectrum of strong types with arithmetic-safe behavior, including support for units and precision — exactly what you want.

⚠️ [Formula.js](https://github.com/formulajs/formula.js): Not Type-Safe, Less Suitable for Complex Types
Formula.js is a port of Excel’s functions. It’s:

Good for basic spreadsheet-like behavior (SUM, AVERAGE, IF, etc.)

Not rich in types — it mostly works on plain numbers and strings

Doesn’t support units, complex numbers, or bignums

It inherits JavaScript’s weak typing — e.g., you can pass strings into numeric functions and it will try to coerce them.

Example:
js
Copier
Modifier
const formula = require('formulajs');

console.log(formula.SUM(1, '2', true)); // returns 4 (coerces '2' and true → 1)
Verdict:
Formula.js is not ideal if your use case requires accurate typing, unit support, or scientific computing.

It's useful only if you're emulating Excel’s simple cell logic.

✅ Best Practice: Use math.js and Define a Type Layer
Normalize Input:

When users assign variables or define formulas, parse and validate inputs early using math.js.

Encapsulate Variables in Rich Types:

Store node/edge variables as math.js Unit, BigNumber, or Fraction objects instead of raw JS primitives.

Build a Type-aware Evaluator:

Use math.evaluate(expr, scope) with a scope containing all variables as rich math.js types.

Example:

js
Copier
Modifier
const scope = {
  a: math.unit('2 m'),
  b: math.unit('5 cm')
};
const result = math.evaluate('a + b', scope); // '2.05 m'
Guard Expressions:

You can define a schema per variable (e.g. type: 'unit', unit: 'm') and enforce it before evaluating a formula.

🔄 Integration Idea for Archicg
When users define formulas in the UI:

Use math.js as your calculation engine.

Provide a type system UI (dropdowns or tags: unit, number, boolean, text, etc.).

Auto-convert or reject based on expected types (e.g. prevent true + "banana").

For reactive propagation, attach observers (RxJS or a custom signal system) to each variable’s change event.

Summary
Use math.js: it's robust, strongly typed, and built for your kind of application.

Avoid formula.js for anything beyond basic numeric logic.

Layer a UI and validation model that captures expected types, and keep everything type-safe before evaluation.

Would you like a sample architecture diagram or code snippet to show how this could work inside Archicg?







Vous avez dit :
can i deal with cytoscape graph data being strongly math.js typed data


ChatGPT a dit :
Yes, you can absolutely combine Cytoscape.js graph data with strongly typed math.js objects, but you must manually manage the typing — Cytoscape.js doesn't enforce or interpret data types beyond plain JavaScript objects.

Here's how to integrate them meaningfully:

✅ Basic Integration Strategy
Cytoscape.js stores data in node/edge .data() objects:

js
Copier
Modifier
cy.add({
  group: 'nodes',
  data: { id: 'n1', value: math.unit('5 cm') }
});
But by default:

.data() will store it as-is.

If you serialize (e.g., for export), it will convert math.js objects to [object Object].

⚠️ Important:
Math.js objects are not serializable to JSON by default.

You need to serialize and deserialize manually.

🧠 Best Practice: Wrap math.js types explicitly
1. Use Custom Field Naming Convention
js
Copier
Modifier
cy.getElementById('n1').data('value_math', math.unit('5 cm'));
And optionally also store a JSON-serializable form:

js
Copier
Modifier
cy.getElementById('n1').data('value_raw', '5 cm');
2. On Load / Deserialization:
Reconstruct math.js objects from strings:

js
Copier
Modifier
const node = cy.getElementById('n1');
const value = math.unit(node.data('value_raw')); // '5 cm' → Unit object
node.data('value_math', value);
⚙️ Example: Propagation Function with math.js Types
js
Copier
Modifier
function propagateUnits(cy, sourceId) {
  const source = cy.getElementById(sourceId);
  const sourceVal = source.data('value_math');

  source.connectedEdges().forEach(edge => {
    const target = edge.target();
    if (target.id() !== source.id()) {
      const factor = edge.data('multiplier') || 1;
      const newVal = math.multiply(sourceVal, factor);
      target.data('value_math', newVal);
      target.data('value_raw', newVal.toString());
    }
  });
}
This lets you propagate rich math types like Units, BigNumber, etc.

🔄 Option: Use math.js's evaluate() with Cytoscape Data
js
Copier
Modifier
const scope = {
  a: math.unit('5 cm'),
  b: math.unit('3 inch')
};

const result = math.evaluate('a + b', scope); // result is a Unit object
You could dynamically build scope from selected node data and allow users to define formulas referencing other node IDs or roles.

🧰 Tooling Considerations
Feature	Cytoscape.js	math.js
Graph structure	✅	❌
Expression parsing	❌	✅
Strong typing	❌	✅
Custom evaluation	⚠️ manual	✅ full
Reactive updates	🔧 custom	🔧 possible with RxJS or observers

✅ Summary: YES, but...
You can use math.js types in Cytoscape.js:

Treat .data() as your semantic data layer.

Manually manage typing and serialization.

Use math.unit(), math.bignumber(), etc., to reconstruct rich objects.

This opens the door to:

Strongly-typed node/edge variables

Expression evaluation using math.js scopes

Propagation mechanisms similar to spreadsheets

Would you like a working code snippet or small demo setup showing this interaction?







Vous avez dit :
ain't math js come with serialisation


ChatGPT a dit :
You're absolutely right to ask — math.js does have built-in serialization and deserialization, but it requires you to use its math.json methods explicitly. It doesn’t serialize automatically via JSON.stringify, because its types are complex (e.g., Unit, BigNumber, Matrix, etc.).

Here’s how you can properly serialize and deserialize math.js objects, including when storing them in tools like Cytoscape.js:

✅ Serialization with math.js
1. Serialize:
Use math.json.stringify() to convert any math.js object into a JSON-safe format.

js
Copier
Modifier
const math = require('mathjs');

const value = math.unit('5 cm');
const serialized = math.json.stringify(value);

console.log(serialized);
// → { "mathjs": "Unit", "unit": "cm", "value": 5 }
This format is fully JSON-compatible.

2. Deserialize:
Use math.json.parse() to convert the JSON back to a math.js object.

js
Copier
Modifier
const parsed = math.json.parse(serialized);

console.log(parsed.toString());
// → '5 cm'
🧠 Using with Cytoscape.js
Since Cytoscape's .data() stores plain JSON-like objects, you can do:

js
Copier
Modifier
// Store
node.data('value_raw', math.json.stringify(math.unit('5 cm')));

// Later, retrieve and restore
const raw = node.data('value_raw');
const unitValue = math.json.parse(raw);
So yes — you can safely store math.js types in Cytoscape graphs with serialization/deserialization using math.json.

Bonus: Support for Many Types
math.json handles:

Unit

BigNumber

Complex

Fraction

Matrix

SymbolNode, OperatorNode (symbolic math trees)

etc.

✅ Summary
Feature	How
Serialize math.js objects	math.json.stringify(obj)
Deserialize to math.js objects	math.json.parse(jsonObj)
Use with Cytoscape .data()	Store stringify result, parse on use
JSON-safe?	✅ Yes

Let me know if you want a minimal wrapper or helper to integrate this cleanly in an Archicg context.







Vous avez dit :
can you give an exemple on what a graph to be imported in json will looks like using both cytoscape and mathjs serialisation deseiralisation


ChatGPT a dit :
Absolutely! Here's a complete, minimal example of a JSON graph structure you can import into Cytoscape.js that includes:

✅ Node and edge data using math.js values (serialized using math.json.stringify)

✅ Fully JSON-safe structure

✅ Manual deserialization using math.json.parse to restore math.js objects for computation

🧾 Example: Cytoscape + Math.js JSON Graph
🔹 Sample Graph:
Node A: value = 5 cm

Node B: value = 3 inch

Edge A→B: multiplier = 2

🔸 JSON Representation (for import)
json
Copier
Modifier
{
  "nodes": [
    {
      "data": {
        "id": "A",
        "value_raw": { "mathjs": "Unit", "unit": "cm", "value": 5 }
      }
    },
    {
      "data": {
        "id": "B",
        "value_raw": { "mathjs": "Unit", "unit": "inch", "value": 3 }
      }
    }
  ],
  "edges": [
    {
      "data": {
        "id": "A_to_B",
        "source": "A",
        "target": "B",
        "multiplier_raw": { "mathjs": "Fraction", "n": 2, "d": 1 }
      }
    }
  ]
}
This JSON is:

Fully compliant with Cytoscape.js (nodes, edges, data)

Compatible with math.js deserialization

💻 JavaScript: Importing and Using It
js
Copier
Modifier
const math = require('mathjs');
const cy = cytoscape({
  container: document.getElementById('cy'),
  elements: graphJson // ← the JSON above
});

// Deserialize math.js objects
cy.nodes().forEach(node => {
  const raw = node.data('value_raw');
  node.data('value_math', math.json.parse(raw));
});

cy.edges().forEach(edge => {
  const raw = edge.data('multiplier_raw');
  edge.data('multiplier_math', math.json.parse(raw));
});

// Example: Compute A's value * multiplier and assign to B
const edge = cy.getElementById('A_to_B');
const source = edge.source();
const target = edge.target();

const sourceVal = source.data('value_math');           // Unit
const multiplier = edge.data('multiplier_math');       // Fraction
const result = math.multiply(sourceVal, multiplier);   // New Unit

target.data('value_math', result);
target.data('value_raw', math.json.stringify(result));
✅ Summary
Aspect	Support
Import graph in JSON	✅ with Cytoscape format
Encode math.js values	✅ with math.json.stringify()
Decode math.js values	✅ with math.json.parse()
Use rich types in propagation	✅ fully supported
JSON-safe storage/export	✅ compatible with localStorage, export, etc.

Would you like a downloadable .json file or a working HTML example for this?







Vous avez dit :
let's give an exemple with more complex data type: real, decimal, etc


ChatGPT a dit :
Great — let’s take it up a level and build a Cytoscape-compatible JSON graph that demonstrates richer math.js types, including:

Unit

BigNumber (for decimals)

Fraction (for precise ratios)

Complex (for complex numbers)

We'll also show how these are serialized using math.json.stringify() so they can be reloaded and evaluated later.

🧾 Example Graph: Rich math.js Types
This graph includes:

Node A: BigNumber (high precision float)

Node B: Fraction (exact ratio)

Node C: Complex number

Node D: Unit (with conversion)

Edges define transformations, e.g. scaling or complex addition

🔸 JSON Graph (Cytoscape-compatible, with serialized math.js values)
json
Copier
Modifier
{
  "nodes": [
    {
      "data": {
        "id": "A",
        "label": "BigNumber",
        "value_raw": { "mathjs": "BigNumber", "value": "123456789.987654321" }
      }
    },
    {
      "data": {
        "id": "B",
        "label": "Fraction",
        "value_raw": { "mathjs": "Fraction", "n": 22, "d": 7 }
      }
    },
    {
      "data": {
        "id": "C",
        "label": "Complex",
        "value_raw": { "mathjs": "Complex", "re": 3, "im": 4 }
      }
    },
    {
      "data": {
        "id": "D",
        "label": "Unit",
        "value_raw": { "mathjs": "Unit", "unit": "m/s", "value": 9.81 }
      }
    }
  ],
  "edges": [
    {
      "data": {
        "id": "A_to_B",
        "source": "A",
        "target": "B",
        "operation": "divide"
      }
    },
    {
      "data": {
        "id": "B_to_C",
        "source": "B",
        "target": "C",
        "operation": "add"
      }
    },
    {
      "data": {
        "id": "C_to_D",
        "source": "C",
        "target": "D",
        "operation": "multiply"
      }
    }
  ]
}
💻 JavaScript: Loading and Using It
js
Copier
Modifier
const math = require('mathjs');

// Load Cytoscape with the JSON
const cy = cytoscape({
  container: document.getElementById('cy'),
  elements: jsonGraph
});

// Deserialize values into math.js objects
cy.nodes().forEach(node => {
  const raw = node.data('value_raw');
  if (raw) {
    const typed = math.json.parse(raw);
    node.data('value_math', typed);
  }
});

// Example: Apply operations along edges
cy.edges().forEach(edge => {
  const src = edge.source();
  const tgt = edge.target();
  const op = edge.data('operation');

  const srcVal = src.data('value_math');
  const tgtVal = tgt.data('value_math');

  let result;
  try {
    switch (op) {
      case 'add':
        result = math.add(srcVal, tgtVal);
        break;
      case 'divide':
        result = math.divide(srcVal, tgtVal);
        break;
      case 'multiply':
        result = math.multiply(srcVal, tgtVal);
        break;
    }

    tgt.data('computed_result', result);
    tgt.data('computed_raw', math.json.stringify(result));
  } catch (err) {
    console.error(`Error computing ${op} between ${src.id()} and ${tgt.id()}:`, err);
  }
});
🧠 Highlights
Type	JSON Example	Notes
BigNumber	{ "mathjs": "BigNumber", "value": "123456789.987654321" }	Precision maintained
Fraction	{ "mathjs": "Fraction", "n": 22, "d": 7 }	Exact ratios
Complex	{ "mathjs": "Complex", "re": 3, "im": 4 }	Full complex numbers
Unit	{ "mathjs": "Unit", "unit": "m/s", "value": 9.81 }	Quantities with dimensions

✅ Summary
With this model, you can:

Store diverse mathematical types in a Cytoscape graph

Serialize/deserialize with math.js

Dynamically apply operations based on graph edges

Extend easily with user-defined logic or expression evaluation

