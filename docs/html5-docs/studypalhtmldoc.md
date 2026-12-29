# Documentation on Study Pal tutorial note

## Making the header

<figure markdown>
![alt text](img/image-86.png)
</figure>


```html
    <header class="header">
        <div class="container">
            <a href="/" class="header__logo">
                <img src="assets/logo.png" alt="logo" />
                <h1>Studypal</h1>
            </a>

            <form action="" method="get" class="header__search">
                <label>
                    <span class="icon search"></span>
                    <input type="text" placeholder="Search for a room">
                </label>
            </form>

            <nav class="header__menu">
                    <div class="header__user">
                        <a href="profile.html">
                            <div class="avatar avatar--medium active">
                                <img src="https://randomuser.me/api/portraits/men/10.jpg" />
                            </div>
                            <p>John Doe <span>@john_doe</span></p>
                        </a>
                        <button class="dropdown-button">
                            <span class="icon chevron-down"></span>
                        </button>
    
                        <div class="dropdown-menu">
                            <a href="settings.html" class="dropdown-item">
                                <img src="assets/tools.svg" alt="tools">
                                <span> Settings </span>
                            </a>
                            <a href="login.html" class="dropdown-item">
                                <img src="assets/sign-out.svg" alt="sign-out">
                                <span>Logout</span>
                            </a>
                        </div>
                    </div>
            </nav>
        </div> <!-- End container-->
    </header> <!-- End Header-->

     <main>
        <div class="container">

        </div><!-- End container-->
    </main><!-- End Main-->
    
```

## Backgrounds and basic framework

<div class='grid' markdown>

<figure markdown>
![alt text](img/image-87.png)
</figure>

```css
:root{
--color-primary-dark: #201e1a;
--color-primary-dark1: #38332a;
--color-primary-dark2: #57586b;
--color-secondary: turquoise;
--color-light: #dcf8ff;
--color-accent: #ffaa00;
--color-gray: gray;
}

/* Intuitive box-sizing model */
*, *::before, *::after {
  box-sizing: border-box;
}

/* Set accessible core body defaults */
body {
    background-color: var(--color-primary-dark);
    color: var(--color-light);
    min-height: 100vh;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
}
```

</div>

We set `:root` for color variations and some default clean-ups

## Header basic styling

<div class="grid" markdown>

![alt text](img/image-88.png)

```css
/* === Including Previous css . . . .
    /*  To clear the default browser styling (blue/purple color and underline) */
a {
  text-decoration: none;
  color: inherit;
}

.container{
    width: 90vw;
    margin: auto;
}
.icon{
    display: inline-block;
    width: 2rem; height: 2rem;
}

/* ====== HEADER STYLE ====== */
.header{
        background-color: var(--color-primary-dark1);
        padding: 1.5rem;
 }
.header > .container {
    display: flex;  
    justify-content: center;
    align-items: center;
    gap: 5rem;
}
.header > .container > :last-child{
    margin-left: auto;
}
```
</div>

## Styling the LOGO

<div class="grid" markdown>

![alt text](img/image-90.png)

```css
/* ------ Logo style ------ */

.header__logo{
    display: flex;
    align-items: center;
    gap: 0.5rem;
}


.header__logo > img{
    width: 2.5em; height: 2.5rem;
}

.header__logo > h1{
    font-weight: 700;
    font-size: 2rem;
    color: var(--color-light)
}
```
</div>

## Styling the SEARCH BOX

<div class='grid' markdown>

<div class="grid" markdown>
<figure markdown>
![alt text](img/image-92.png)
</figure>

```html
<!-- ...  -->
            <form action="" method="get" class="header__search">
                <label>
                    <span class="icon search"></span>
                    <input type="text" placeholder="Search for a room">
                </label>
            </form>
<!--  -->
```

</div>

```css
/* ------ Search Menu style ------*/
.header__search{
    flex-grow: 1;
}

.header__search > label{
    display: flex;
    align-items: center;
    gap: 1rem;
    justify-content:left;
    min-width: 400px;
    background-color: var(--color-primary-dark2);
    padding: 0.5rem 1rem;
    
}

.header__search .icon.search{
    background-color: var(--color-gray);
    mask: url("assets/search.svg") no-repeat center / contain;
    -webkit-mask: url("assets/search.svg") no-repeat center / contain;
}

.header__search input{
    background-color: transparent;
    border: none;
    outline: none;
    color: var(--color-light);
    flex-grow: 1;
}

.header__search input::placeholder{
    color: var(--color-gray);
    font-weight: 700;
    font-size: 1.2rem;
}

```

</div>


## Styling for the MENU & USER PROFILE Side

```html
            <nav class="header__menu">
                    <div class="header__user">
                        <a href="profile.html">
                            <div class="avatar">
                                <img src="https://randomuser.me/api/portraits/men/10.jpg" />
                            </div>
                            <p>John Doe <span>@john_doe</span></p>
                        </a>
                        <button class="dropdown-button">
                            <span class="icon chevron-down"></span>
                        </button>
    
                        <div class="dropdown-menu">
                            <a href="settings.html" class="dropdown-item">
                                <img src="assets/tools.svg" alt="tools">
                                <span> Settings </span>
                            </a>
                            <a href="login.html" class="dropdown-item">
                                <img src="assets/sign-out.svg" alt="sign-out">
                                <span>Logout</span>
                            </a>
                        </div>
                    </div>
            </nav>
```


```css
/* ------ Header Menu ------ */
.header__user{
    display: flex;
    align-items: center;
    gap: 2em;
}

.avatar {
    display: inline-block;
    width: 3rem; height: 3rem;
    border: var(--color-secondary) 2px solid ;
    border-radius: 50%;
}

.avatar > img{
    border-radius: 50%;
        width: 2.8rem; height: 2.8rem;
    object-fit: cover;
    object-position: center;
}

.header__menu a{
    display: flex;
    gap: 1rem;
    font-weight: 500;
}

.header__menu p{
    line-height: 1.2;
}

.header__menu span {
    color: var(--color-accent);
    font-weight: 400;
    display: block;
}

.header__menu .dropdown-button{
    background-color: transparent;
    border: none;
    outline: none;
}
.header__menu .icon.chevron-down{
    background-color: var(--color-gray);
    mask: url("assets/chevron-down.svg") no-repeat center / contain;
    width: 1.5rem;
}

/* Drop downdown style - Temporary hide*/
.dropdown-menu{
    display: none;
}
```

<figure  markdown>
![alt text](img/image-93.png)
</figure>