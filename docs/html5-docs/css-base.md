# CSS Code Snippet

```css
/* Base CSS formatting */
:root {
    /* color-scheme: dark; */
	font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
	font-synthesis: none;
	text-rendering: optimizeLegibility;
	-webkit-font-smoothing: antialiased;
	-moz-osx-font-smoothing: grayscale;

	--color-text: #e5e7eb;
	--color-background: #111827;

}

*, *::before, *::after {
	box-sizing: border-box;
}

html {
	font-size: 100%;
	-webkit-text-size-adjust: 100%;
	scroll-behavior: smooth;
}

body {
	margin: 0;
	color: #212529;
	background-color: #fff;
	font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
	font-size: 1rem;
	line-height: 1.5;
}

h1, h2, h3, h4, h5, h6, p {
	margin: 0 0 1rem;
}

img, picture, video, canvas, svg {
	display: block;
	max-width: 100%;
}

button, input, select, textarea {
	font: inherit;
}

button, [type="button"], [type="submit"] {
	cursor: pointer;
}

a {
	color: #0d6efd;
	text-decoration: none;
}

a:hover {
	text-decoration: underline;
}

:focus-visible {
	outline: 2px solid #0d6efd;
	outline-offset: 2px;
}

```