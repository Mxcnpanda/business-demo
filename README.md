
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Revive Mobile | Phone Repair</title>

    <style>
        /* GENERAL STYLING */

        * {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f6f8fb;
            color: #142033;
        }

        .wrap {
            max-width: 1130px;
            margin: auto;
        }

        /* HEADER AND NAVIGATION */

        header {
            background: #101b2e;
            color: white;
        }

        nav {
            max-width: 1180px;
            margin: auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 24px;
            gap: 20px;
            flex-wrap: wrap;
        }

        .brand {
            font-size: 25px;
            font-weight: 900;
            letter-spacing: -1px;
        }

        .brand span {
            color: #57e0c1;
        }

        nav a {
            color: #dce5ef;
            text-decoration: none;
            margin-left: 24px;
            font-size: 14px;
        }

        /* BUTTONS */

        .btn, button {
            display: inline-block;
            background: #57e0c1;
            color: #102438;
            border: none;
            border-radius: 8px;
            padding: 15px 24px;
            font-weight: 800;
            text-decoration: none;
            cursor: pointer;
            font-size: 15px;
            transition: 0.3s;
        }

        .btn:hover, button:hover {
            background: #36c5a5;
            transform: translateY(-2px);
        }

        /* HERO SECTION */

        .hero {
            background: radial-gradient(
                ellipse at 80% 50%,
                #24495b,
                #101b2e 65%
            );
            color: white;
            padding: 80px 24px;
        }

        .hero .wrap {
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            align-items: center;
            gap: 65px;
        }

        .eyebrow {
            font-size: 12px;
            font-weight: 800;
            letter-spacing: 3px;
            color: #159b82;
        }

        .hero .eyebrow {
            color: #57e0c1;
        }

        h1 {
            font-size: clamp(42px, 6vw, 76px);
            line-height: 1.03;
            letter-spacing: -3px;
            margin: 20px 0;
        }

        h1 span {
            color: #57e0c1;
        }

        p {
            line-height: 1.7;
            color: #607086;
        }

        .hero p {
            color: #b9c9da;
            font-size: 18px;
            max-width: 520px;
        }

        /* PHONE GRAPHIC */

        .phone {
            width: 210px;
            height: 390px;
            border: 7px solid #a8bdc9;
            border-radius: 37px;
            background: linear-gradient(
                145deg,
                #162b43,
                #236c73
            );
            margin: auto;
            transform: rotate(12deg);
            box-shadow: 25px 30px 70px #0007;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .phone::before {
            content: "";
            position: absolute;
            top: 10px;
            width: 65px;
            height: 17px;
            background: #101b2e;
            border-radius: 20px;
        }

        .phone div {
            text-align: center;
            font-size: 65px;
            color: #57e0c1;
        }

        .phone small {
            display: block;
            font-size: 16px;
            color: white;
            letter-spacing: 2px;
        }

        /* BUSINESS HIGHLIGHTS */

        .strip {
            background: white;
            border-bottom: 1px solid #e1e7ee;
            padding: 24px;
            display: flex;
            justify-content: center;
            gap: 65px;
            flex-wrap: wrap;
            font-weight: bold;
            font-size: 14px;
        }

        .strip span {
            color: #159b82;
        }

        /* SERVICES SECTION */

        section {
            padding: 76px 24px;
        }

        h2 {
            font-size: 38px;
            letter-spacing: -1.5px;
            margin: 12px 0;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 32px;
        }

        .card {
            background: white;
            border: 1px solid #e0e7ee;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 8px 24px #10243808;
            transition: 0.3s;
        }

        .grid .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 30px #10243815;
        }

        .symbol {
            font-size: 30px;
            color: #159b82;
        }

        .card h3 {
            font-size: 22px;
        }

        .price {
            font-size: 23px;
            font-weight: 800;
            color: #159b82;
        }

        .card a {
            color: #147e70;
            font-weight: bold;
            text-decoration: none;
        }

        /* QUOTE SECTION */

        .quote {
            background: #e8f3f2;
        }

        .quote .wrap {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 55px;
            align-items: center;
        }

        label {
            display: block;
            font-size: 13px;
            font-weight: bold;
            margin: 14px 0 7px;
        }

        input, select {
            width: 100%;
            padding: 13px;
            border: 1px solid #cbd5df;
            border-radius: 7px;
            background: white;
            font: inherit;
        }

        form button {
            width: 100%;
            margin-top: 20px;
        }

        #result {
            padding: 12px 0;
            color: #147e70;
            font-weight: bold;
        }

        /* FOOTER */

        footer {
            background: #101b2e;
            color: white;
            padding: 32px 24px;
        }

        footer p {
            color: #a9b9cc;
        }

        .demo {
            font-size: 12px;
            background: #e5eaf0;
            color: #46566b;
            text-align: center;
            padding: 8px;
        }

        /* MOBILE RESPONSIVENESS */

        @media (max-width: 700px) {

            .hero .wrap,
            .quote .wrap,
            .grid {
                grid-template-columns: 1fr;
            }

            .hero {
                padding: 50px 24px;
            }

            .phone {
                height: 300px;
                width: 165px;
            }

            .strip {
                gap: 18px;
            }

            nav a {
                margin-left: 0;
                margin-right: 12px;
            }

            section {
                padding: 48px 20px;
            }
        }

    </style>
</head>

<body>

    <!-- DEMO DISCLAIMER -->

    <div class="demo">
        CONCEPT WEBSITE • Demonstration Only
    </div>

    <!-- HEADER -->

    <header>
        <nav>

            <div class="brand">
                revive<span>mobile.</span>
            </div>

            <div>
                <a href="#services">Services</a>
                <a href="#about">About</a>
                <a href="#quote" class="btn">
                    Get a Quote
                </a>
            </div>

        </nav>
    </header>

    <!-- HERO SECTION -->

    <div class="hero">
        <div class="wrap">

            <div>

                <div class="eyebrow">
                    LOCAL DEVICE REPAIR
                </div>

                <h1>
                    Broken phone?<br>
                    <span>We've got you.</span>
                </h1>

                <p>
                    Get back to what matters. Convenient
                    smartphone and tablet repairs,
                    straightforward pricing and friendly service.
                </p>

                <a class="btn" href="#quote">
                    Find Your Repair →
                </a>

            </div>

            <div class="phone">
                <div>
                    ✓
                    <small>BACK TO LIFE.</small>
                </div>
            </div>

        </div>
    </div>

    <!-- BUSINESS HIGHLIGHTS -->

    <div class="strip">

        <div>
            <span>✓</span> Transparent Pricing
        </div>

        <div>
            <span>✓</span> Convenient Service
        </div>

        <div>
            <span>✓</span> Phones & Tablets
        </div>

    </div>

    <!-- SERVICES SECTION -->

    <section id="services">
        <div class="wrap">

            <div class="eyebrow">
                OUR SERVICES
            </div>

            <h2>Small fixes. Big difference.</h2>

            <p>Choose the repair your device needs.</p>

            <div class="grid">

                <!-- SCREEN REPAIR -->

                <div class="card">

                    <div class="symbol">▣</div>

                    <h3>Screen Repair</h3>

                    <p>
                        Cracked glass, display problems
                        or unresponsive touch.
                    </p>

                    <div class="price">From $79</div>

                    <p>
                        <a href="#quote"
                           onclick="choose('Screen repair')">
                            Get a Quote →
                        </a>
                    </p>

                </div>

                <!-- BATTERY REPLACEMENT -->

                <div class="card">

                    <div class="symbol">ϟ</div>

                    <h3>Battery Replacement</h3>

                    <p>
                        Give your device a fresh start
                        when battery life falls short.
                    </p>

                    <div class="price">From $49</div>

                    <p>
                        <a href="#quote"
                           onclick="choose('Battery replacement')">
                            Get a Quote →
                        </a>
                    </p>

                </div>

                <!-- CHARGING PORT REPAIR -->

                <div class="card">

                    <div class="symbol">◎</div>

                    <h3>Charging Port Repair</h3>

                    <p>
                        Find out why your device
                        isn't charging properly.
                    </p>

                    <div class="price">From $59</div>

                    <p>
                        <a href="#quote"
                           onclick="choose('Charging port repair')">
                            Get a Quote →
                        </a>
                    </p>

                </div>

            </div>

        </div>
    </section>

    <!-- INTERACTIVE QUOTE SECTION -->

    <section class="quote" id="quote">
        <div class="wrap">

            <div>

                <div class="eyebrow">
                    LET'S GET IT FIXED
                </div>

                <h2>Your repair starts here.</h2>

                <p>
                    Select your device and repair type
                    to receive a starting estimate.
                    Final pricing depends on the model
                    and inspection.
                </p>

            </div>

            <form class="card" id="form">

                <h3>Request a Repair Estimate</h3>

                <label for="device">
                    Device Brand
                </label>

                <select id="device" required>
                    <option value="">Choose your device</option>
                    <option>Apple</option>
                    <option>Samsung</option>
                    <option>Google</option>
                    <option>Motorola</option>
                    <option>Other</option>
                </select>

                <label for="model">
                    Device Model
                </label>

                <input
                    id="model"
                    placeholder="e.g. iPhone 15"
                    required
                >

                <label for="repair">
                    Repair Needed
                </label>

                <select id="repair" required>
                    <option>Screen repair</option>
                    <option>Battery replacement</option>
                    <option>Charging port repair</option>
                    <option>Other issue</option>
                </select>

                <button type="submit">
                    View Estimate →
                </button>

                <div id="result" role="status"></div>

            </form>

        </div>
    </section>

    <!-- ABOUT SECTION -->

    <section id="about">
        <div class="wrap">

            <div class="eyebrow">
                ABOUT US
            </div>

            <h2>Technology keeps you connected.</h2>

            <p>
                At Revive Mobile, we understand how
                important your devices are to your
                everyday life. Our goal is to make
                device repairs simple, convenient
                and affordable.
            </p>

            <a class="btn" href="#quote">
                Get Started
            </a>

        </div>
    </section>

    <!-- FOOTER -->

    <footer>
        <div class="wrap">

            <div class="brand">
                revive<span>mobile.</span>
            </div>

            <p>
                Sample business website.
                All prices are illustrative.
                No requests are transmitted.
            </p>

            <p>
                © 2026 Revive Mobile
            </p>

        </div>
    </footer>

    <!-- JAVASCRIPT -->

    <script>

        // Automatically select the requested repair

        function choose(repair) {
            document.getElementById("repair").value = repair;
        }

        // Repair pricing

        const repairPrices = {
            "Screen repair": 79,
            "Battery replacement": 49,
            "Charging port repair": 59
        };

        // Calculate the estimated price

        document.getElementById("form")
            .addEventListener("submit", function(event) {

                event.preventDefault();

                const brand =
                    document.getElementById("device").value;

                const model =
                    document.getElementById("model").value;

                const repair =
                    document.getElementById("repair").value;

                const price = repairPrices[repair];

                const result =
                    document.getElementById("result");

                if (price !== undefined) {

                    result.textContent =
                        brand + " " + model +
                        " — Estimated starting price: $" +
                        price.toFixed(2) +
                        ". Final pricing requires inspection.";

                } else {

                    result.textContent =
                        "Your device requires an inspection " +
                        "before an estimate can be provided.";

                }

            });

    </script>

</body>
</html>
