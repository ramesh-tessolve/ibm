

# Page layout with HTML Tags
```bash

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML + CSS + JavaScript Example</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
        }

        header, footer {
            background-color: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background-color: #f4f4f4;
            padding: 10px;
        }

        nav a {
            margin-right: 15px;
            text-decoration: none;
        }

        main {
            padding: 20px;
        }

        section {
            background-color: #f8f8f8;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 5px;
        }

        button {
            padding: 10px 15px;
            background-color: blue;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background-color: darkblue;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>Welcome to My Website</h1>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </nav>

    <!-- Main Content -->
    <main>

        <section>
            <h2>About Us</h2>
            <p id="message">
                Click the button to change this text.
            </p>

            <button onclick="changeText()">
                Change Text
            </button>
        </section>

        <section>
            <h2>Show Current Time</h2>

            <button onclick="showTime()">
                Show Time
            </button>

            <p id="time"></p>
        </section>

    </main>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 My Website</p>
    </footer>

    <!-- JavaScript -->
    <script>

        // Change paragraph text
        function changeText() {
            document.getElementById("message").innerHTML =
                "Hello Ramesh! JavaScript changed this content.";
        }

        // Display current date & time
        function showTime() {
            const currentTime = new Date();

            document.getElementById("time").innerHTML =
                currentTime.toLocaleString();
        }

        // Execute when page loads
        window.onload = function () {
            console.log("Page Loaded Successfully");
        };

    </script>

</body>
</html>

```


# Section Vs Article
```bash
<main>

    <section>
        <h2>Electronics</h2>

        <article>
            <h3>iPhone 18</h3>
            <p>Price: ₹89,999</p>
        </article>

        <article>
            <h3>Samsung S30</h3>
            <p>Price: ₹79,999</p>
        </article>
    </section>

</main>
```


# Structure
```bash
html
├── head
│   ├── meta
│   ├── title
│   └── style
│
└── body
    ├── header
    ├── nav
    ├── main
    │   ├── section
    │   ├── article
    │   └── aside
    └── footer


```