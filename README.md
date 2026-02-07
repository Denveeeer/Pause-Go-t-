{\rtf1\ansi\ansicpg1252\cocoartf2639
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;\f1\fnil\fcharset0 AppleColorEmoji;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww28600\viewh18000\viewkind0
\pard\tx566\tx1133\tx1700\tx2267\tx2834\tx3401\tx3968\tx4535\tx5102\tx5669\tx6236\tx6803\pardirnatural\partightenfactor0

\f0\fs24 \cf0 <!DOCTYPE html>\
<html lang="fr">\
<head>\
<meta charset="UTF-8">\
<title>Ma Marque - Gobelets</title>\
\
<style>\
body \{\
    margin: 0;\
    font-family: Arial, sans-serif;\
    background-color: #f5f5f5;\
\}\
header \{\
    background: black;\
    color: white;\
    padding: 25px;\
    text-align: center;\
\}\
nav \{\
    background: #222;\
    padding: 10px;\
    display: flex;\
    justify-content: space-around;\
    color: white;\
\}\
nav span \{\
    cursor: pointer;\
\}\
.container \{\
    padding: 30px;\
    display: grid;\
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));\
    gap: 20px;\
\}\
.product \{\
    background: white;\
    padding: 20px;\
    border-radius: 10px;\
    text-align: center;\
    box-shadow: 0 0 10px rgba(0,0,0,0.1);\
\}\
.product img \{\
    width: 100%;\
    border-radius: 10px;\
\}\
.price \{\
    color: green;\
    font-size: 18px;\
    font-weight: bold;\
\}\
button \{\
    background: black;\
    color: white;\
    border: none;\
    padding: 10px;\
    border-radius: 5px;\
    cursor: pointer;\
    margin-top: 10px;\
\}\
button:hover \{\
    background: #444;\
\}\
#cart \{\
    background: white;\
    padding: 20px;\
    margin: 20px;\
    border-radius: 10px;\
\}\
footer \{\
    background: black;\
    color: white;\
    text-align: center;\
    padding: 15px;\
\}\
</style>\
</head>\
\
<body>\
\
<header>\
<h1>MA MARQUE 
\f1 \uc0\u55358 \u56676 
\f0 </h1>\
<p>Gobelets personnalis\'e9s & styl\'e9s</p>\
</header>\
\
<nav>\
<span onclick="scrollToSection('shop')">Boutique</span>\
<span onclick="scrollToSection('cart')">Panier 
\f1 \uc0\u55357 \u57042 
\f0  (<span id="count">0</span>)</span>\
<span onclick="order()">Commander</span>\
</nav>\
\
<section id="shop" class="container">\
\
<div class="product">\
<img src="https://via.placeholder.com/300">\
<h3>Gobelet Classique</h3>\
<p class="price">5 \'80</p>\
<button onclick="addToCart('Gobelet Classique', 5)">Ajouter au panier</button>\
</div>\
\
<div class="product">\
<img src="https://via.placeholder.com/300">\
<h3>Gobelet Premium</h3>\
<p class="price">8 \'80</p>\
<button onclick="addToCart('Gobelet Premium', 8)">Ajouter au panier</button>\
</div>\
\
<div class="product">\
<img src="https://via.placeholder.com/300">\
<h3>Gobelet Personnalis\'e9</h3>\
<p class="price">10 \'80</p>\
<button onclick="addToCart('Gobelet Personnalis\'e9', 10)">Ajouter au panier</button>\
</div>\
\
</section>\
\
<section id="cart">\
<h2>
\f1 \uc0\u55357 \u57042 
\f0  Panier</h2>\
<ul id="cartItems"></ul>\
<p><strong>Total : <span id="total">0</span> \'80</strong></p>\
<button onclick="order()">Commander via WhatsApp</button>\
</section>\
\
<div id="paypal-button-container" style="padding:30px;"></div>\
\
<script src="https://www.paypal.com/sdk/js?client-id=sb&currency=EUR"></script>\
\
<script>\
let cart = [];\
let total = 0;\
\
function addToCart(name, price) \{\
    cart.push(\{name, price\});\
    total += price;\
    document.getElementById("total").innerText = total;\
    document.getElementById("count").innerText = cart.length;\
\
    let li = document.createElement("li");\
    li.innerText = name + " - " + price + " \'80";\
    document.getElementById("cartItems").appendChild(li);\
\}\
\
paypal.Buttons(\{\
    createOrder: function(data, actions) \{\
        if (total === 0) \{\
            alert("Votre panier est vide !");\
            return;\
        \}\
        return actions.order.create(\{\
            purchase_units: [\{\
                amount: \{\
                    value: total.toString()\
                \}\
            \}]\
        \});\
    \},\
    onApprove: function(data, actions) \{\
        return actions.order.capture().then(function(details) \{\
            alert("Paiement effectu\'e9 par " + details.payer.name.given_name + " 
\f1 \uc0\u55356 \u57225 
\f0 ");\
        \});\
    \}\
\}).render('#paypal-button-container');\
</script>\
}
