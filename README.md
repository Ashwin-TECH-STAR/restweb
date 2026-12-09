# Ex.05 Complex Problem: Restaurant Website
## Date:5/11/26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Spice Route Kitchen</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

<header>
    <div class="bar">
        <a class="logo" href="index.html">Spice Route Kitchen</a>
        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </div>
</header>

<section class="hero">
    <h1>Welcome to Spice Route Kitchen</h1>
    <p>Authentic South Indian flavours, served with love</p>
    <a class="btn" href="menu.html">View Our Menu</a>
</section>

<main>
    <p class="about">
        At Spice Route Kitchen every dish is slow-cooked
        with hand-ground spices and fresh local ingredients.
        Join us for family dinners, weekend brunches and celebrations.
    </p>

    <h2>Chef's Specials</h2>

    <div class="grid">
        <div class="card">
            <img src="images/food1.svg">
            <div class="in">
                <h3>Chicken Chettinad</h3>
                <p>Fiery pepper-roasted chicken curry</p>
                <p class="price">₹280</p>
            </div>
        </div>

        <div class="card">
            <img src="images/food3.svg">
            <div class="in">
                <h3>Hyderabadi Biryani</h3>
                <p>Dum-cooked saffron rice with spices</p>
                <p class="price">₹320</p>
            </div>
        </div>

        <div class="card">
            <img src="images/food5.svg">
            <div class="in">
                <h3>Masala Dosa</h3>
                <p>Crisp crepe with spiced potato filling</p>
                <p class="price">₹120</p>
            </div>
        </div>
    </div>

    <h2>Opening Hours</h2>

    <div class="info">
        <p><b>Mon - Fri:</b> 11:00 AM - 10:30 PM</p>
        <p><b>Sat - Sun:</b> 8:00 AM - 11:30 PM</p>
    </div>
</main>

<footer>
    <p>© 2026 Spice Route Kitchen. All rights reserved.</p>
    <p>Designed and developed by M ASHWIN</p>
</footer>

</body>
</html>



:root {
    --maroon: #7a1f2b;
    --dark: #4a1019;
    --gold: #e0a526;
    --cream: #fff8ec;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Georgia, serif;
    background: var(--cream);
    color: #2b2118;
    line-height: 1.6;
}

header {
    background: var(--maroon);
}

.bar {
    max-width: 1100px;
    margin: auto;
    display: flex;
    justify-content: space-between;
    padding: 15px;
}

.logo {
    color: var(--gold);
    font-size: 25px;
    font-weight: bold;
    text-decoration: none;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: var(--gold);
}

.hero {
    background: linear-gradient(
        rgba(74,16,25,.55),
        rgba(74,16,25,.55)
    ), url(../images/banner.svg) center/cover;
    color: white;
    text-align: center;
    padding: 110px 20px;
}

.hero h1 {
    font-size: 40px;
    color: var(--gold);
}

.btn {
    display: inline-block;
    background: var(--gold);
    color: var(--dark);
    padding: 12px 28px;
    text-decoration: none;
    border-radius: 30px;
}

main {
    max-width: 1100px;
    margin: auto;
    padding: 40px 20px;
}

h2 {
    color: var(--maroon);
    text-align: center;
    margin: 25px;
}

.about {
    text-align: center;
    margin-bottom: 40px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(
        auto-fit, minmax(240px, 1fr)
    );
    gap: 24px;
}

.card {
    background: white;
    text-align: center;
    border-radius: 10px;
    overflow: hidden;
}

.card img {
    width: 100%;
}

.card .in {
    padding: 15px;
}

.card h3 {
    color: var(--maroon);
}

.price {
    color: var(--dark);
    font-weight: bold;
}

.info {
    background: white;
    padding: 25px;
    max-width: 700px;
    margin: auto;
}

footer {
    background: var(--dark);
    color: white;
    text-align: center;
    padding: 22px;
}

```

## OUTPUT:
<img width="910" height="1287" alt="image" src="https://github.com/user-attachments/assets/1626d4ef-ca67-4136-91f1-1b0340de26c6" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
