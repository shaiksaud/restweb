# Ex.05 Complex Problem: Restaurant Website
## Date:27-11-2026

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
restaurent.html
```
<html>
<head>
    <title>Bhai Biriyani</title>
    <link rel="stylesheet" href="restaurent.css">
</head>
<body>
    <header>
        <nav>
            <a href="restaurent.html">Home</a>
            <a href="adminstration.html">Adminstration</a>
            <a href="menu.html">Menu</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>
    <div class="banner">
         <img src="bhai biriyani.png" width="250" height="200">
        <h1>Bhai Biriyani</h1>
        <p>
            Discover the finest dining experience with exquisite flavors, exceptional service, 
            and a warm atmosphere that will leave you wanting more.
        </p>
    </div>        
    <footer>
        <p>Designed by Shaik Saud.S - (26013211) &copy; 2026</p>
    </footer>

</body>
</html>
```
restaurent.css
```
header {
            display: flex;
            position: fixed;
            width: 100%;
            top: 0;
            left: 0;
            justify-content: space-between;
            background-color: gold;
            color: white;
        }
        body {
            margin: 0;
            font-family: 'Arial', sans-serif;
            background-color: red;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: gold;
            padding: 10px 20px;
        }

        nav a {
            color: black;
            text-decoration: none;
            margin: 0 15px;
            font-size: 1.1em;
        }

        nav a:hover {
            color: #f39c12;
        }
        
        .banner {
            height: 100vh;
            background: url('banner2.jpg') no-repeat center center/cover;
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
        }

        .banner h1 {
            font-size: 4em;
            margin: 0;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.7);
        }

        .banner p {
            font-size: 1.5em;
            margin: 20px 0;
            max-width: 600px;
            line-height: 1.5;
        }

        .banner a {
            padding: 15px 30px;
            background-color: #f39c12;
            color: white;
            font-size: 1.2em;
            text-decoration: none;
            border-radius: 5px;
            transition: background-color 0.3s;
        }

        .banner a:hover {
            background-color: #d35400;
        }

       footer {
    background: black;
    color: #d4af37;
    text-align: center;
    padding: 18px;
    border-top: 2px solid #d4af37;
    position: fixed;
    bottom: 0;
    width: 100%;
}
```
contact.html
```
<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>
      <header>
        <h1>contact</h1>
    </header>
    <div class="box">
        <p>We'd love to hear from you! Whether you have questions about our menu, want to make a reservation, or just want to share your dining experience, we're here to help.</p>
        <br><p>Our Contact : 1231456478</p>
        <br><p>For inquiries, catering, or special events, reach out via email at bhaibiriyani@gmail.com .</p> 
        <p>Follow us on social media for updates and specials. We cant wait to welcome you to our table!</p>
        <br><br>
    </div>
  <footer>
        <p>Designed by Shaik Saud.S - (26013211) &copy; 2026</p>
    </footer>

</body>
</html>

```
contact.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: red;
    color: white;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}


header {
    background: gold;
    color: black;
    text-align: center;
    padding: 30px;
    border-bottom: 3px solid #d4af37;
}

header h1 {
    font-size: 36px;
    text-transform: uppercase;
    letter-spacing: 3px;
}


.box {
    background: #222222;
    width: 70%;
    max-width: 750px;
    margin: 70px auto;
    padding: 40px;
    border-radius: 15px;
    text-align: center;
    line-height: 1.8;
}

.box p {
    font-size: 17px;
    margin-bottom: 15px;
    color: #eeeeee;
}


.box p:nth-child(2),
.box p:nth-child(3) {
    color: #d4af37;
    font-weight: bold;
}

footer {
    background: #000000;
    color: #d4af37;
    text-align: center;
    padding: 18px;
    margin-top: auto;
    border-top: 2px solid #d4af37;
}

footer p {
    font-size: 14px;
}

```
adminstration.html
```
<html>

<head>

    <title>Administration</title>
    <link rel="stylesheet" href="adminstration.css">
</head>

<body>
    <header>
        <h1>Our Administration Team</h1>
    </header>
    <div class="admin">
        <div class="team"><img src="saud1.jpeg"><h2>Founder</h2></div>
        <div class="team"><img src="shakeel.png"><h2>Manager</h2></div>
        <div class="team"><img src="chef.png"><h2>Head Chef</h2></div>
        <div class="team"><img src="delivery.png"><h2>Delivery Guy</h2></div>
    </div>
    <footer>
        <p>Designed by Shaik Saud.S - (26013211) &copy; 2026</p>
    </footer>

</body>
</html>

```
adminstration.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: red;
    color: white;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

header {
    background-color: gold;
    color: black;
    text-align: center;
    padding: 30px;
    border-bottom: 3px solid #d4af37;
}

header h1 {
    font-size: 32px;
    letter-spacing: 2px;
}

.admin {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 35px;
    padding: 60px 30px;
}

.team {
    background-color: #222;
    width: 230px;
    padding: 20px;
    text-align: center;
    border: 2px solid #d4af37;
    border-radius: 12px;
    box-shadow: 0 5px 15px rgba(212,175,55,0.2);
    transition: 0.3s;
}

.team img {
    width: 180px;
    height: 180px;
    object-fit: cover;
    border-radius: 5px;
    border: 3px solid #d4af37;
    margin-bottom: 15px;
}

.team h2 {
    color: #d4af37;
    font-size: 21px;
    margin-top: 10px;
}

.team:hover {
    transform: translateY(-10px);
    box-shadow: 0 8px 25px rgba(212,175,55,0.5);
    background-color: #333;
}

footer {
    background-color: black;
    color: #d4af37;
    text-align: center;
    padding: 18px;
    margin-top: auto;
    border-top: 2px solid #d4af37;
}

footer p {
    font-size: 14px;
}

    header h1 {
        font-size: 24px;
    }

    .admin {
        padding: 30px 15px;
        gap: 20px;
    }

    .team {
        width: 220px;
    }

    .team img {
        width: 170px;
        height: 170px;
    }
```
menu.html
```
<html>
<head>
    <title>Restaurant Menu</title>
     <link rel="stylesheet" href="menu.css">
</head>
<body bgcolor="gold">
    
    <header>
        <h1>Our Menu</h1>
        <p>Experience the art of flavor with our chef-crafted menu.</p>
    </header>
    <div class="container">
        <div class="menu-grid">
           
            <div class="menu-item">
                <img src="chicken biriyani.jpg" alt="chicken biriyani">
                <div class="menu-item-content">
                    <h3>Chicken Biryani</h3>
                    <p>Juicy, spiced chicken layered with fragrant rice, fresh herbs, and warm whole spices. Served hot for a rich, comforting meal.</p>
                    <p class="price">Rs.149</p>
                </div>
            </div>

            <div class="menu-item">
                <img src="mutton biriyani.jpg" alt="mutton biriyani">
                <div class="menu-item-content">
                    <h3>Mutton Biryani</h3>
                    <p>Tender, slow-cooked mutton infused with aromatic spices and layered with long-grain rice. Deep, savory flavor in every bite.</p>
                    <p class="price">Rs.249</p>
                </div>
            </div>
  
            <div class="menu-item">
                <img src="fish biriyani.jpg" alt="fish biriyani">
                <div class="menu-item-content">
                    <h3>Fish Biryani</h3>
                    <p> Flaky, marinated fish fillets gently layered with spiced, fragrant rice and fresh herbs. Light yet flavorful with delicate coastal warmth.</p>
                    <p class="price">Rs.239</p>
                </div>
            </div>

            
            <div class="menu-item">
                <img src="tandoori.jpg" alt="tandoori">
                <div class="menu-item-content">
                    <h3>Tandoori</h3>
                    <p>Tandoori chicken is bone-in chicken marinated in spiced yogurt and roasted in a traditional clay tandoor oven.</p>
                    <p class="price">Rs.350</p>
                </div>
            </div>

            <div class="menu-item">
                <img src="shawarma.jpg" alt="shawarma">
                <div class="menu-item-content">
                    <h3>Shawarma</h3>
                    <p>Juicy, spice-marinated chicken slow-roasted on a vertical spit, wrapped in soft pita with crisp veggies, pickles, and creamy garlic sauce.</p>
                    <p class="price">Rs.150</p>
                </div>
            </div>

            <div class="menu-item">
                <img src="chicken 65.jpg" alt="chicken 65">
                <div class="menu-item-content">
                    <h3>Chicken 65</h3>
                    <p>Golden, crunchy chicken bites tempered with aromatic curry leaves, garlic, and red chilies.</p>
                    <p class="price">Rs.129</p>
                </div>
            </div>

            
            <div class="menu-item">
                <img src="falooda.jpg" alt="falooda">
                <div class="menu-item-content">
                    <h3>Falooda</h3>
                    <p>A chilled, layered dessert drink combining sweet rose syrup, vermicelli, soaked basil seeds (sabja), and milk, topped with ice cream and nuts.</p>
                    <p class="price">Rs.199</p>
                </div>
            </div>

            <div class="menu-item">
                <img src="fried rice.jpg" alt="fried rice">
                <div class="menu-item-content">
                    <h3>Chicken Fried Rice</h3>
                    <p>Wok-tossed long-grain rice stir-fried with tender chicken, crisp vegetables, and savory soy seasoning over high heat.</p>
                    <p class="price">Rs.149</p>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <p>Designed by Shaik Saud.S - (26013211) &copy; 2026</p>
    </footer>

</body>
</html>
```
menu.css
```
 body {
            margin: 0;
            font-family: 'Arial', sans-serif;
            background-color: red;
        }

        header {
            width: 100%;
            justify-content: space-between;
            background-color: gold;
            color: white;
            text-align: center;
            padding: 40px;

        }

        header h1 {
            margin: 0;
            font-size: 2.5em;
        }

        header p {
            margin: 10px 0;
            font-size: 1.2em;
        }

        .container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 20px;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .menu-item {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .menu-item:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
        }

        .menu-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .menu-item-content {
            padding: 15px;
            text-align: center;
        }

        .menu-item-content h3 {
            margin: 10px 0;
            font-size: 1.5em;
            color: #333;
        }

        .menu-item-content p {
            margin: 5px 0;
            font-size: 1em;
            color: #666;
        }

        .menu-item-content .price {
            font-size: 1.2em;
            color: #d35400;
            font-weight: bold;
        }

       footer {
    background: black;
    color: #d4af37;
    text-align: center;
    padding: 18px;
    border-top: 2px solid #d4af37;
    position: fixed;
    bottom: 0;
    width: 100%;
       }
```
## OUTPUT:
![alt text](<Screenshot 2026-11-27 145613.png>)
![alt text](<Screenshot 2026-11-27 145624.png>)
![alt text](<Screenshot 2026-11-27 145640.png>)
![alt text](<Screenshot 2026-11-27 145652.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
