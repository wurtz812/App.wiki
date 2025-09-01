<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>My Orders</title>

  <link rel="stylesheet" href="../css/main.css"/>
  <script src="../js/auth.js" defer></script>
</head>
<body>
  <header>
    <h1>Business App</h1>
    <nav>
      <a href="../home/index.html">Home</a>
      <a href="../products/product.html">Products</a>
      <a href="../orders/checkout.html">Orders</a>
      <a href="../orders/my-orders.html">My Orders</a>
      <span id="userDisplay" style="margin-left: 10px; font-weight: bold;"></span>
    </nav>
  </header>

  <main>
    <h2>My Orders</h2>
    <p id="ordersMsg"></p>
    <table border="1" cellpadding="10" cellspacing="0" style="width:100%; text-align:left; display:none;" id="ordersTable">
      <thead>
        <tr>
          <th>Product</th>
          <th>Quantity</th>
          <th>Payment Method</th>
          <th>Date</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody id="ordersBody"></tbody>
    </table>
  </main>

  <footer>
    <p>&copy; 2025 Business App</p>
  </footer>


</body>
</html>