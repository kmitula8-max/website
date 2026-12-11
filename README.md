# Ex.05 Restaurant Website
# Date:16/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
HOME PAGE:
<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden - Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🍽️ Spice Garden</h1>
    <p>Delicious Food, Happy Moments!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<section class="hero">
    <h2>Welcome to Spice Garden</h2>
    <p>Enjoy fresh, tasty and delicious food with us.</p>
    <a href="menu.html" class="btn">Explore Our Menu</a>
</section>

<section class="about">
    <h2>About Our Restaurant</h2>
    <p>
        Spice Garden is a family restaurant offering
        delicious food, friendly service and a pleasant
        dining experience.
    </p>
</section>

<section class="features">
    <h2>Why Choose Us?</h2>

    <div class="food-container">

        <div class="food">
            <h3>🍕 Fresh Food</h3>
            <p>Fresh ingredients and delicious taste.</p>
        </div>

        <div class="food">
            <h3>🛵 Fast Delivery</h3>
            <p>Quick and safe home delivery.</p>
        </div>

        <div class="food">
            <h3>😊 Best Service</h3>
            <p>Friendly service and happy moments.</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
</footer>

</body>
</html>
```
MENU PAGE:
```
[menu.html](menu.html)

## Administration Page
<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🍽️ Spice Garden</h1>
    <p>Administration Dashboard</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<section>
    <h2>Admin Dashboard</h2>
    <p>Welcome to Spice Garden Administration!</p>

    <div class="food-container">

        <div class="food">
            <h3>Total Food Items</h3>
            <h2 id="foodCount">10</h2>
        </div>

        <div class="food">
            <h3>Total Orders</h3>
            <h2>25</h2>
        </div>

        <div class="food">
            <h3>Customers</h3>
            <h2>40</h2>
        </div>

    </div>
</section>

<section class="admin-form">
    <h2>Add New Food Item</h2>

    <form id="foodForm">

        <input type="text" id="foodName"
            placeholder="Enter Food Name" required>

        <input type="number" id="foodPrice"
            placeholder="Enter Food Price" required min="1">

        <button type="submit" class="btn">
            Add Food Item
        </button>

    </form>

    <h2>Food Management</h2>

    <ul id="foodList">
        <li>Paneer Butter Masala - ₹180</li>
        <li>Paneer Pizza - ₹250</li>
        <li>Chicken Burger - ₹120</li>
        <li>Idli with Coconut Chutney - ₹90</li>
        <li>Veg Samosa - ₹40</li>
        <li>Chocolate Ice Cream - ₹80</li>
        <li>Paneer Roast - ₹50</li>
        <li>Butter Chicken - ₹220</li>
        <li>Cheese Pizza - ₹160</li>
        <li>Caramelised Vanilla Ice Cream - ₹70</li>
    </ul>

</section>

<footer>
    <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>

</body>
</html>
```
CONTACT PAGE:
```
[menu.html](menu.html)

## Administration Page
<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden - Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🍽️ Spice Garden</h1>
    <p>Administration Dashboard</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact</a>
</nav>

<section>
    <h2>Admin Dashboard</h2>
    <p>Welcome to Spice Garden Administration!</p>

    <div class="food-container">

        <div class="food">
            <h3>Total Food Items</h3>
            <h2 id="foodCount">10</h2>
        </div>

        <div class="food">
            <h3>Total Orders</h3>
            <h2>25</h2>
        </div>

        <div class="food">
            <h3>Customers</h3>
            <h2>40</h2>
        </div>

    </div>
</section>

<section class="admin-form">
    <h2>Add New Food Item</h2>

    <form id="foodForm">

        <input type="text" id="foodName"
            placeholder="Enter Food Name" required>

        <input type="number" id="foodPrice"
            placeholder="Enter Food Price" required min="1">

        <button type="submit" class="btn">
            Add Food Item
        </button>

    </form>

    <h2>Food Management</h2>

    <ul id="foodList">
        <li>Paneer Butter Masala - ₹180</li>
        <li>Paneer Pizza - ₹250</li>
        <li>Chicken Burger - ₹120</li>
        <li>Idli with Coconut Chutney - ₹90</li>
        <li>Veg Samosa - ₹40</li>
        <li>Chocolate Ice Cream - ₹80</li>
        <li>Paneer Roast - ₹50</li>
        <li>Butter Chicken - ₹220</li>
        <li>Cheese Pizza - ₹160</li>
        <li>Caramelised Vanilla Ice Cream - ₹70</li>
    </ul>

</section>

<footer>
    <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>

</body>
</html>
```
JAVASCRIPT PROGRAM:
```
let foods = JSON.parse(localStorage.getItem("foods") || "[]");

let foodForm = document.getElementById("foodForm");
let foodList = document.getElementById("foodList");
let foodCount = document.getElementById("foodCount");
let menuItems = document.getElementById("menuItems");

function addToList(food) {
    let li = document.createElement("li");
    li.textContent = food.name + " - ₹" + food.price;
    foodList.appendChild(li);
}

if (foodForm) {

    foods.forEach(addToList);

    foodCount.textContent = 10 + foods.length;

    foodForm.addEventListener("submit", function(e) {

        e.preventDefault();

        let food = {
            name: document.getElementById("foodName").value,
            price: document.getElementById("foodPrice").value
        };

        foods.push(food);

        localStorage.setItem("foods", JSON.stringify(foods));

        addToList(food);

        foodCount.textContent = 10 + foods.length;

        foodForm.reset();
    });
}

if (menuItems) {

    foods.forEach(function(food) {

        let card = document.createElement("div");
        card.className = "food";

        let name = document.createElement("h3");
        name.textContent = food.name;

        let price = document.createElement("p");
        price.textContent = "₹" + food.price;

        card.append(name, price);
        menuItems.appendChild(card);
    });
}

let contactForm = document.getElementById("contactForm");

if (contactForm) {

    contactForm.addEventListener("submit", function(e) {

        e.preventDefault();

        document.getElementById("feedbackMessage").textContent =
            "Thank you for your feedback!";

        contactForm.reset();
    });
}
```
# OUTPUT:
HOME PAGE:
<img width="1600" height="903" alt="image" src="https://github.com/user-attachments/assets/5fb05a3c-005c-47ac-a2e0-b85d7cb2ac4c" />
MENU PAGE:
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/8adfa9ee-40fb-4eaa-9b55-2a49378fe534" />
ADMINISTRATION PAGE:
<img width="1600" height="868" alt="image" src="https://github.com/user-attachments/assets/a8d6fb77-a8a1-4d0b-905d-0f22d315f162" />
CONTACT PAGE:
<img width="1600" height="898" alt="image" src="https://github.com/user-attachments/assets/2bd63946-ff2e-4670-acf4-6c13d0207a4b" />








# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
