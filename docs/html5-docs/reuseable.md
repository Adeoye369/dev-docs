# REUSABLE CODE SNIPPET

## Basic HTML Defaults with CSS

```css
/* Intuitive box-sizing model */
*, *::before, *::after {
  box-sizing: border-box;
}

/* Remove default margins (except on native dialogs) */
*:not(dialog) {
  margin: 0;
}

/* Set accessible core body defaults */
body {
  min-height: 100vh;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

/* Make media responsive by default */
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

/* Inherit fonts for form controls */
input, button, textarea, select {
  font: inherit;
}

/* Improve text wrapping and prevent overflows */
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

p {
  text-wrap: pretty;
}

h1, h2, h3, h4, h5, h6 {
  line-height: 1.1;
  text-wrap: balance;
}

/* Remove list styles only when using an explicit list role */
ul[role='list'], ol[role='list'] {
  list-style: none;
  padding: 0;
}

/* To clear the default browser styling (blue/purple color and underline) */
a {
  text-decoration: none;
  color: inherit;
}

/* Create a root stacking context (useful for React/Next.js) */
#root, #__next {
  isolation: isolate;
}
```


## Modal Popup

The cleanest modern way to build a modal popup in both Vanilla JavaScript is by using the native HTML `<dialog>` element. It handles accessibility, focus trapping, backdrop overlays, and closing via the Escape key out of the box.

For more info on Modal Dialog, check [Mozilla Dialog offical page](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog){target=blank}

```html
<button id="openBtn">Open Modal</button>

        <dialog id="myModal">
        <h2>Hello World</h2>    
        <p>This is a native HTML modal popup.</p>
        <button id="closeBtn">Close</button>
        </dialog>

        <style>
        dialog {
            border: none;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
        }

        /* Style the dark background overlay */
        dialog::backdrop {
            background: rgba(0, 0, 0, 0.5);
        }
        </style>

        <script>
            const modal = document.getElementById('myModal');
            const openBtn = document.getElementById('openBtn');
            const closeBtn = document.getElementById('closeBtn');

            // Open the modal
            openBtn.addEventListener('click', () => {
            modal.showModal();
            });

            // Close via button
            closeBtn.addEventListener('click', () => {
            modal.close();
            });

            // Optional: Close when clicking outside the modal box
            modal.addEventListener('click', (event) => {
            if (event.target === modal) {
                modal.close();
            }
            });

        </script>
```

###  More on Modal

You can have modal with having to use javascript by using the in-built `command` and `popover`
to make it show. 
More on [Mozilla Dialog offical page](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog){target=blank}


```html
        <!-- Modal Display -->
        <button command="show-modal" commandfor="my-dialog1">Open w/Command</button>

        <dialog id="my-dialog1">
        <p>This dialog was opened using an invoker command.</p>
        <button commandfor="my-dialog1" command="close">Close</button>
        </dialog>

        <!-- Non Modal display -->
        <button popovertarget="my-dialog2">Open w/Popover</button>

        <dialog id="my-dialog2" popover>
        <p>This dialog was opened using a popovertargetaction attribute.</p>
        <button popovertarget="my-dialog2" popovertargetaction="hide">Close</button>
        </dialog>
```


## Custom List Modification
<div class = "grid" markdown>

<figure markdown>
![alt text](img/image-85.png)
```html
<!-- Navigation menu: bullets removed, accessibility preserved -->
<nav aria-label="Main">
  <ul role="list" class="nav-list">
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>

<!-- Custom numbered steps: default numbers removed, custom counters added -->
<ol role="list" class="step-list">
  <li>Create an account</li>
  <li>Verify your email</li>
  <li>Start building</li>
</ol>

<!-- Standard article list: keeps default browser bullets because it has no role="list" -->
<ul>
  <li>Regular bullet point one</li>
  <li>Regular bullet point two</li>
</ul>
```
</figure>




```css
    /* 1. The Reset Rule */
/* Only removes bullets/numbers if role="list" is explicitly present */
ul[role='list'],ol[role='list'] {
  list-style: none; padding: 0; margin: 0;
}
.nav-list {display: flex;gap: 1.5rem;}
.nav-list a {
    text-decoration: none; color: #1a1a1a;
    font-weight: 600;
}
.step-list {display: grid; gap: 0.75rem; }

/* 1. Initialize your custom counter on the list */
.step-list {
  list-style: none;
  padding: 0; margin: 0;
  display: grid; gap: 0.75rem;

  counter-reset: step-counter; 
}

/* 2. Increment it on every list item */
.step-list li {
  display: flex; gap: 0.75rem;
  align-items: center;

  counter-increment: step-counter;
}

/* 3. Display your custom counter */
.step-list li::before {
  content: counter(step-counter);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.75rem; height: 1.75rem;
  border-radius: 50%;
  background-color: #0066cc;
  color: white;
  font-size: 0.875rem;
  font-weight: bold;
}
```

</div>

## Simple tab Click

![alt text](img/image-94.png)

```html
<div class="tab-demo">
        <div class="container">
            <div class="tabs-group">

                    <button class="tab active" data-p-target="grid-basic">Grid Basics</button>
                    <button class="tab"        data-p-target="grid-auto">Grid Auto rows</button>
                    <button class="tab"        data-p-target="bento">Grid Bento</button>
                    <button class="tab"        data-p-target="stacking">Grid Stacking</button>
                    <button class="tab"        data-p-target="responsive">Grid Responsive</button>
            </div>

            <div class="panels-group">
                    <div class="panel active" id="grid-basic">
                        <h2>Grid Basics </h2>
                        <p>Latest updates here.</p>
                    </div>
            
                    <div class="panel" id="grid-auto">
                        <h2>Grid Auto Rows </h2>
                        <p>Latest updates here.</p>
                    </div>
            
                    <div class="panel" id="bento">
                        <h2>Grid Bento Example </h2>
                        <p>Latest updates here.</p>
                    </div>
            
                    <div class="panel" id="stacking">
                        <h2>Grid Stacking </h2>
                        <p>Latest updates here.</p>
                    </div>
            
                    <div class="panel" id="responsive">
                        <h2>Responsive Grid Example </h2>
                        <p>Latest updates here.</p>
                    </div>
            </div>
           
        </div>
  
</div>
```

```js
const tabs = document.querySelectorAll('.tab')
const panels = document.querySelectorAll('.panel')

tabs.forEach( tab => tab.addEventListener('click', ()=>{

        // hide all active tabs and panels
        tabs.forEach(t => t.classList.remove('active'))
        panels.forEach(p => p.classList.remove('active'))

        // make tab active
        tab.classList.add('active') 

        // make panel active
        const panelTarget = document.getElementById(tab.dataset.pTarget)
        panelTarget.classList.add('active')
    })

)
```

```css
  @import url('https://googleapis.com');
    body {font-family: 'poppins', sans-serif;}

    button {border-radius: 5px; border: none; box-shadow: 0px 2px 3px gray ;}

    .tab-demo  > .container{
        max-width: min(600px, 80vw);
        margin:auto;

        display: grid;
        grid-template-columns: 150px 1fr;
        gap: 10px;
        background-color: #caf7ff;
        padding: 0.5rem;
    }

    .tabs-group{
        margin-top: 2rem;
        display: flex; 
        flex-direction: column;
    }
    .tab {margin-bottom: 5px;}
    .tab.active {color: white; background-color: rgb(0, 162, 162);}

    .panel { display: none;}
    .panel.active{
        display: block;
        animation: fadeIn 0.5s ease-in-out forwards;
    }

    .panel h2 {color: rgb(0, 162, 162);}
    .panel > p {
        background-color:aliceblue ;
        min-height: 300px; padding: 5px;margin: 5px;
    }

    @keyframes fadeIn {
        from{ opacity: 0; } to{ opacity: 1; }
    }
```