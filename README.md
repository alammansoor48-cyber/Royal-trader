# Royal-trader

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Traders - Tent & Decoration Material | Price Calculator</title>
    <meta name="description" content="ROYAL TRADERS Jagdishpur Amethi - Tent, Shamiana, Decoration. Instant price calculator. Call 8545909560">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Arial, sans-serif; }
        body { line-height: 1.6; color: #333; }
        .container { max-width: 1200px; margin: auto; padding: 0 20px; }
        header { background: linear-gradient(rgba(139,0,0,0.9), rgba(139,0,0,0.9)), url('https://images.unsplash.com/photo-1511795409834-ef04bbd61622?w=1200') center/cover; 
                 color: #fff; padding: 80px 0; text-align: center; }
        header h1 { font-size: 3rem; letter-spacing: 2px; }
        .btn { display: inline-block; background: #FFD700; color: #8B0000; padding: 14px 28px; 
               text-decoration: none; font-weight: bold; border-radius: 6px; margin: 8px; border: none; cursor: pointer; }
        .btn-green { background: #25D366; color: #fff; }
        .section { padding: 60px 0; }
        .section h2 { text-align: center; margin-bottom: 40px; color: #8B0000; font-size: 2.2rem; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; }
        .card { border: 1px solid #e0e0e0; border-radius: 10px; overflow: hidden; background: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.08); }
        .card img { width: 100%; height: 220px; object-fit: cover; }
        .card-content { padding: 20px; }
        .card h3 { color: #8B0000; margin-bottom: 8px; font-size: 1.3rem; }
        .spec { font-size: 0.9rem; color: #666; margin: 8px 0; }
        #calculator { background: #fff8e1; border: 2px solid #FFD700; border-radius: 12px; padding: 30px; max-width: 600px; margin: 0 auto; }
        .calc-row { margin-bottom: 20px; }
        .calc-row label { display: block; font-weight: bold; margin-bottom: 8px; color: #8B0000; }
        .calc-row select, .calc-row input { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 6px; font-size: 1rem; }
        #result { background: #008000; color: #fff; padding: 20px; border-radius: 8px; text-align: center; font-size: 1.3rem; margin-top: 20px; display: none; }
        #contact { background: #f8f8f8; }
        .contact-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; text-align: center; }
        footer { background: #222; color: #ccc; text-align: center; padding: 25px 0; }
        .whatsapp-float { position: fixed; bottom: 20px; right: 20px; background: #25D366; color: #fff; 
                          padding: 15px 20px; border-radius: 50px; text-decoration: none; font-weight: bold; z-index: 100; }
    </style>
</head>
<body>
    <a href="https://wa.me/918545909560" class="whatsapp-float">WhatsApp Us</a>
    
    <header>
        <div class="container">
            <h1>ROYAL TRADERS</h1>
            <p>Tent & Decoration Material - Instant Price Calculator</p>
            <a href="#calculator" class="btn">Calculate Price Now</a>
            <a href="tel:8545909560" class="btn btn-green">Call: 8545909560</a>
        </div>
    </header>

    <section class="section">
        <div class="container">
            <h2>Instant Price Calculator</h2>
            <div id="calculator">
                <div class="calc-row">
                    <label>Select Product</label>
                    <select id="product">
                        <option value="">Choose Product</option>
                        <option value="canvas">Waterproof Tent Canvas</option>
                        <option value="shamiana">Shamiana Canvas</option>
                        <option value="carpet">Velvet Event Carpet</option>
                        <option value="pagoda">Pagoda Tent 15x15 Set</option>
                    </select>
                </div>
                <div class="calc-row" id="sizeRow" style="display:none;">
                    <label>Enter Size</label>
                    <div style="display:flex; gap:10px;">
                        <input type="number" id="length" placeholder="Length ft">
                        <input type="number" id="width" placeholder="Width ft">
                    </div>
                </div>
                <div class="calc-row" id="qtyRow" style="display:none;">
                    <label>Quantity</label>
                    <input type="number" id="quantity" value="1" min="1">
                </div>
                <button class="btn" onclick="calculatePrice()" style="width:100%;">Calculate Price</button>
                <div id="result"></div>
                <p style="text-align:center; margin-top:15px; font-size:0.9rem;">*Estimated price. Final rate on WhatsApp. GST extra.</p>
            </div>
        </div>
    </section>

    <section class="section" id="products">
        <div class="container">
            <h2>All Products</h2>
            <div class="grid">
                <div class="card">
                    <img src="https://images.unsplash.com/photo-1621831712614-9d739dbe4d34?w=600" alt="Pagoda Tent">
                    <div class="card-content">
                        <h3>Pagoda Tent 15x15 ft Set</h3>
                        <p class="spec">MS Frame + 650 GSM Canvas + 4 Walls</p>
                        <p>Complete ready set. Wind resistant for events.</p>
                    </div>
                <div class="card">
                    <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=600" alt="Tent Canvas">
                    <div class="card-content">
                        <h3>Waterproof Tent Canvas</h3>
                        <p class="spec">650 GSM PVC | 15x15 to 40x60 ft | White/Red/Blue</p>
                        <p>100% waterproof, UV resistant, 5+ year life.</p>
                    </div>
                </div>
                <div class="card">
                    <img src="https://images.unsplash.com/photo-1520854221256-71a8ae4a124d?w=600" alt="Flowers">
                    <div class="card-content">
                        <h3>Artificial Flower Decoration</h3>
                        <p class="spec">Marigold, Rose Panels, Wisteria | Washable</p>
                        <p>Reusable 50+ times. For mandap, stage, entry.</p>
                    </div>
                <div class="card">
                    <img src="https://images.unsplash.com/photo-1619983081563-430f63602796?w=600" alt="Chair Cover">
                    <div class="card-content">
                        <h3>Velvet Chair Cover + Bow</h3>
                        <p class="spec">Spandex | Red/Golden/White/Blue | MOQ 50</p>
                        <p>Stretch fit for banquet
