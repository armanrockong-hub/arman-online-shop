
Arman Online Store - Full package with Admin Panel
--------------------------------------------------

Files:
- index.html         -> Main shop (Bengali primary). Use index.html locally.
- styles.css         -> White simple theme styles.
- site.js            -> Product & ordering logic (localStorage stock & orders).
- payment.html       -> Simulated  test gateway.
- success.html       -> Shows payment result and thank you message.
- admin.html         -> Admin panel (login: admin / 1234).
- admin.css          -> Admin styles.
- admin.js           -> Admin logic: view orders, adjust stock, add products.
- arman-logo.png     -> Logo file (replace if needed).

How to use:
1. Unzip the package.
2. Open index.html in a browser to preview the shop.
3. Replace phone number(s) in index.html if needed.
4. Admin: open admin.html, login with username `admin` and password `1234`.
5. To simulate payment: order a product -> pay -> click 'Simulate Payment Success'.

Notes:
- This is a client-side/demo implementation (no real server). Orders and stock are stored in browser localStorage.
- For production you should add a backend, real payment gateway credentials, and secure admin authentication.
