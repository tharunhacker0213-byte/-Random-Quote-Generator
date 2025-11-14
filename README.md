<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Quote App</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f4f4;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            width: 300px;
            text-align: center;
        }

        #quote {
            font-size: 18px;
            margin-bottom: 15px;
            font-style: italic;
        }

        #author {
            font-size: 16px;
            color: #555;
            margin-bottom: 20px;
        }

        button {
            padding: 10px 20px;
            font-size: 16px;
            border: none;
            border-radius: 5px;
            background: #007BFF;
            color: white;
            cursor: pointer;
        }

        button:hover {
            background: #0056b3;
        }
    </style>
</head>

<body>

    <div class="container">
        <div id="quote">Loading quote...</div>
        <div id="author"></div>
        <button onclick="newQuote()">New Quote</button>
    </div>

    <script>
        const quotes = [
            { text: "The best way to predict your future is to create it.", author: "Peter Drucker" },
            { text: "Success is not final, failure is not fatal.", author: "Winston Churchill" },
            { text: "Believe you can and you’re halfway there.", author: "Theodore Roosevelt" },
            { text: "Dream big and dare to fail.", author: "Norman Vaughan" },
            { text: "Your time is limited, don’t waste it living someone else’s life.", author: "Steve Jobs" }
        ];

        function newQuote() {
            let random = Math.floor(Math.random() * quotes.length);
            document.getElementById("quote").textContent = quotes[random].text;
            document.getElementById("author").textContent = "- " + quotes[random].author;
        }

        // Load a quote when the app starts
        newQuote();
    </script>

</body>
</html>
