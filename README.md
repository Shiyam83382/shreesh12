
<!DOCTYPE html>
<html>
<head>
    <title>Casio Watch</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f2f2;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .watch-card {
            background: white;
            width: 300px;
            padding: 25px;
            text-align: center;
            border-radius: 15px;
            box-shadow: 0 5px 20px #ccc;
        }

        .watch-card img {
            width: 220px;
            height: 220px;
            object-fit: contain;
        }

        h2 {
            color: #222;
        }

        .price {
            color: #e63946;
            font-size: 24px;
            font-weight: bold;
        }

        button {
            background: black;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #e63946;
        }
    </style>
</head>
<body>

<div class="watch-card">
    <img src="https://placehold.co/300x300?text=Casio+Watch"
         alt="Casio Watch">

    <h2>Casio Digital Watch</h2>

    <p>Stylish | Durable | Water Resistant</p>

    <p class="price">₹2,495</p>

    <button onclick="alert('Thank you for shopping!')">
        Buy Now
    </button>
</div>

</body>
</html>
