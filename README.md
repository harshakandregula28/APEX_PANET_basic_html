<!DOCTYPE html>
<html>

<head>
    <title>My Simple Webpage</title>

    <!-- Internal CSS -->
    <style>
        body {
            background-color: #333;
            font-family: Arial, sans-serif;
            text-align: center;
        }



        h1 {
            color: blue;
        }

        p {
            font-size: 18px;
            color: whitesmoke;
        }

        img {
            border: 3px solid black;
            border-radius: 10px;
        }

        a {
            color: green;
            text-decoration: none;
            font-weight: bold;
        }

        button {
            background-color: orange;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: darkorange;
        }
    </style>
</head>

<body>

    <!-- Heading -->
    <h1>Welcome to My Website</h1>

    <!-- Paragraph -->
    <p>This is a simple webpage created using HTML, CSS, and JavaScript.</p>

    <!-- Image -->
    <img src="https://via.placeholder.com/300" alt="Sample Image">

    <br><br>

    <!-- Link -->
    <p>
        Visit
        <a href="https://www.google.com" target="_blank">Google</a>
    </p>

    <br>

    <!-- Button with JavaScript -->
    <button onclick="showMessage()">Click Me</button>

    <!-- JavaScript -->
    <script>
        function showMessage() {
            alert("Hello! You clicked the button 🎉");
        }
    </script>

</body>

</html>
