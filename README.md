<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Degrees Cafe</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; }
        header { background-color: #8B4513; color: white; text-align: center; padding: 20px; }
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
        .section { margin-bottom: 40px; }
        .menu-item { display: flex; margin-bottom: 20px; border: 1px solid #ddd; padding: 10px; background: white; }
        .menu-item img { width: 150px; height: 100px; object-fit: cover; margin-right: 20px; }
        .menu-item h3 { margin: 0; }
        .menu-item p { margin: 5px 0; }
        .filter { text-align: center; margin-bottom: 20px; }
        .filter button { margin: 0 10px; padding: 10px; background: #8B4513; color: white; border: none; cursor: pointer; }
        .filter button:hover { background: #654321; }
        footer { background-color: #333; color: white; text-align: center; padding: 10px; }
    </style>
</head>
<body>
    <header>
        <h1>Degrees Cafe</h1>
        <p>Welcome to Degrees Cafe - Your cozy spot for coffee and bites!</p>
    </header>

    <div class="container">
        <section class="section" id="about">
            <h2>About Us</h2>
            <p>Degrees Cafe is located at Jl. Sudirman No. 123, Jakarta, Indonesia. We're open from 7 AM to 10 PM daily. Contact us at +62 123 456 789 or visit our Google Maps page.</p>
            <img src="https://via.placeholder.com/800x400?text=Cafe+Interior" alt="Cafe Interior" style="width:100%; max-width:800px;">
        </section>

        <section class="section" id="menu">
            <h2>Menu</h2>
            <div class="filter">
                <button onclick="filterMenu('all')">All</button>
                <button onclick="filterMenu('coffee')">Coffee</button>
                <button onclick="filterMenu('food')">Food</button>
            </div>
            <div id="menu-list">
                <!-- Coffee Items -->
                <div class="menu-item coffee">
                    <img src="https://via.placeholder.com/150x100?text=Espresso" alt="Espresso">
                    <div>
                        <h3>Espresso</h3>
                        <p>Rich and bold coffee. Price: IDR 25,000</p>
                    </div>
                </div>
                <div class="menu-item coffee">
                    <img src="https://via.placeholder.com/150x100?text=Latte" alt="Latte">
                    <div>
                        <h3>Latte</h3>
                        <p>Creamy latte with milk. Price: IDR 35,000</p>
                    </div>
                </div>
                <div class="menu-item coffee">
                    <img src="https://via.placeholder.com/150x100?text=Cappuccino" alt="Cappuccino">
                    <div>
                        <h3>Cappuccino</h3>
                        <p>Foamy cappuccino. Price: IDR 30,000</p>
                    </div>
                </div>
                <!-- Food Items -->
                <div class="menu-item food">
                    <img src="https://via.placeholder.com/150x100?text=Sandwich" alt="Sandwich">
                    <div>
                        <h3>Chicken Sandwich</h3>
                        <p>Grilled chicken with veggies. Price: IDR 45,000</p>
                    </div>
                </div>
                <div class="menu-item food">
                    <img src="https://via.placeholder.com/150x100?text=Cake" alt="Cake">
                    <div>
                        <h3>Chocolate Cake</h3>
                        <p>Decadent chocolate slice. Price: IDR 20,000</p>
                    </div>
                </div>
                <div class="menu-item food">
                    <img src="https://via.placeholder.com/150x100?text=Salad" alt="Salad">
                    <div>
                        <h3>Garden Salad</h3>
                        <p>Fresh mixed greens. Price: IDR 40,000</p>
                    </div>
                </div>
            </div>
        </section>

        <section class="section" id="photos">
            <h2>Gallery</h2>
            <div style="display: flex; flex-wrap: wrap; gap: 10px;">
                <img src="https://via.placeholder.com/300x200?text=Cafe+Exterior" alt="Cafe Exterior" style="width:300px;">
                <img src="https://via.placeholder.com/300x200?text=Food+Display" alt="Food Display" style="width:300px;">
                <img src="https://via.placeholder.com/300x200?text=Customer+Area" alt="Customer Area" style="width:300px;">
            </div>
        </section>
    </div>

    <footer>
        <p>&copy; 2023 Degrees Cafe. All rights reserved.</p>
    </footer>

    <script>
        function filterMenu(category) {
            const items = document.querySelectorAll('.menu-item');
            items.forEach(item => {
                if (category === 'all' || item.classList.contains(category)) {
                    item.style.display = 'flex';
                } else {
                    item.style.display = 'none';
                }
            });
        }
    </script>
</body>
</html>
