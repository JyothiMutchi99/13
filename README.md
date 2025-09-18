!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h2> DOM-model Event </h2>
    <button id="btn">click Me</button>
    <p id="msg"1 class="out"></p>
    <script>
        document.getElementById("btn").onclick= function(){
            document.getElementById("msg").innerText=arguments
            "Handle with property";
        };
    </script>   
</body>
</html>
