<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>.out {color:antiquewhite;font-weight:bold;} </style>
</head>
<body>
    <h2> InLine Event</h2>
    <button onclick="showMessage()">Click Me</button>
    <p id="msg" class="out"></p>
    <script>
        function showMessage() {
            document.getElementById("msg").innerText="Button Clicked!!";
        }
    </script>
</body>
</html>
