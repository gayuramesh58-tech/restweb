# Ex.07 Restaurant Website
## Date:1/12/2026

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
Publish the website in the given URL.

## PROGRAM:
~~~
<!DOCTYPE html>
<html>
<head>
<title>Food Zone Restaurant</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #fff8ef;
}

header {
    background: #25150f;
    color: white;
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: orange;
    font-size: 28px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

.login {
    background: orange;
    color: white;
    border: none;
    padding: 12px 25px;
    border-radius: 25px;
    cursor: pointer;
}

.hero {
    min-height: 420px;
    background: linear-gradient(90deg,
    rgba(0,0,0,0.85), rgba(0,0,0,0.2)),
    url("https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=1400");
    background-size: cover;
    background-position: center;
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 60px 10%;
}

.hero h1 {
    font-size: 48px;
    color: orange;
    margin-bottom: 20px;
}

.hero p {
    font-size: 18px;
    margin-bottom: 25px;
}

.hero button {
    width: 150px;
    padding: 14px;
    background: orange;
    color: white;
    border: none;
    border-radius: 25px;
    cursor: pointer;
}

.menu {
    text-align: center;
    padding: 55px 20px;
}

.menu h2 {
    font-size: 32px;
    color: #542719;
    margin-bottom: 10px;
}

.subtitle {
    color: #777;
    margin-bottom: 35px;
}

.food-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.food-card {
    background: white;
    width: 240px;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 5px 20px #0002;
    transition: 0.3s;
    padding-bottom: 20px;
}

.food-card:hover {
    transform: translateY(-10px);
}

.food-card img {
    width: 100%;
    height: 170px;
    object-fit: cover;
}

.food-card h3 {
    margin: 15px;
    color: #542719;
}

.food-card p {
    color: #e87916;
    font-weight: bold;
    margin-bottom: 15px;
}

.food-card button {
    background: #e87512;
    color: white;
    border: none;
    padding: 11px 25px;
    border-radius: 20px;
    cursor: pointer;
}

.food-card button:hover {
    background: #542719;
}

.about {
    background: #302019;
    color: white;
    text-align: center;
    padding: 45px 20px;
}

.contact {
    text-align: center;
    padding: 35px;
    background: #fff0dc;
}

footer {
    background: #25150f;
    color: white;
    text-align: center;
    padding: 18px;
}

@media(max-width:700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 7px;
    }

    .hero h1 {
        font-size: 34px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🍽 FOOD ZONE</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <button class="login" onclick="alert('Welcome to Food Zone!')">
        Login
    </button>
</header>

<section class="hero" id="home">

    <h1>Delicious Food<br>For Every Mood!</h1>

    <p>Fresh ingredients, amazing taste and unforgettable moments.</p>

    <button onclick="location.href='#menu'">
        Explore Menu
    </button>

</section>

<section class="menu" id="menu">

    <h2>Our Popular Dishes</h2>

    <p class="subtitle">
        Taste the happiness in every bite!
    </p>

    <div class="food-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500" alt="Pizza">
            <h3>Italian Pizza</h3>
            <p>Price: &#8377;199</p>
            <button onclick="alert('Pizza added to cart!')">
                Add to Cart
            </button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500" alt="Burger">
            <h3>Cheese Burger</h3>
            <p>Price: &#8377;149</p>
            <button onclick="alert('Burger added to cart!')">
                Add to Cart
            </button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1563379091339-03246963d96c?w=500" alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p>Price: &#8377;220</p>
            <button onclick="alert('Biryani added to cart!')">
                Add to Cart
            </button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?w=500" alt="Dosa">
            <h3>Masala Dosa</h3>
            <p>Price: &#8377;100</p>
            <button onclick="alert('Dosa added to cart!')">
                Add to Cart
            </button>
        </div>

    </div>
</section>

<section class="about" id="about">
    <h2>About Our Restaurant</h2>
    <p>We serve delicious and fresh food with love and care.</p>
</section>

<section class="contact" id="contact">
    <h2>Contact Us</h2>
    <p>Email: foodzone@gmail.com</p>
    <p>Location: Chennai, Tamil Nadu</p>
</section>

<footer>
    <p>© 2026 Food Zone | All Rights Reserved</p>
</footer>

</body>
</html>
~~~

## OUTPUT:
<img width="1267" height="405" alt="Screenshot 2026-12-01 185744" src="https://github.com/user-attachments/assets/fad82a71-c68b-40ce-afbb-2bde1c2909b3" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
