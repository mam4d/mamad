<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sample Page</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: system-ui, -apple-system, sans-serif;
            line-height: 1.6;
            color: #333;
            background: #f5f5f5;
        }

        header {
            background: #2c3e50;
            color: #fff;
            padding: 1.5rem;
            text-align: center;
        }

        nav a {
            color: #3498db;
            text-decoration: none;
            margin-right: 1rem;
        }

        nav a:hover {
            text-decoration: underline;
        }

        main {
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        section {
            background: #fff;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            margin-bottom: 1.5rem;
        }

        h2 {
            color: #2c3e50;
            margin-bottom: 1rem;
        }

        .button {
            display: inline-block;
            background: #27ae60;
            color: #fff;
            padding: 0.6rem 1.2rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
        }

        .button:hover {
            background: #219a52;
        }

        footer {
            text-align: center;
            padding: 1rem;
            color: #777;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

<header>
    <h1>Sample Page</h1>
    <nav>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>
    <section id="about">
        <h2>About This Page</h2>
        <p>This is a simple, semantic HTML5 page with embedded CSS. It demonstrates:</p>
        <ul>
            <li>Semantic structure (<code>header</code>, <code>main</code>, <code>section</code>, <code>footer</code>)</li>
            <li>Responsive design via the viewport meta tag</li>
            <li>Basic interactivity with JavaScript</li>
        </ul>
    </section>

    <section id="contact">
        <h2>Get in Touch</h2>
        <button class="button" id="greetBtn">Say Hello</button>
        <p id="message"></p>
    </section>
</main>

<footer>
    &copy; 2026 Sample Page. All rights reserved.
</footer>

<script>
    document.getElementById('greetBtn').addEventListener('click', function () {
        document.getElementById('message').textContent = 'Hello! Thanks for visiting.';
    });
</script>

</body>
</html>
