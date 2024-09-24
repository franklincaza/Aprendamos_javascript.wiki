#  Aprendamos JS
 
Bienvenidos a este Repositorio donde enseñaremos a usar JavaScript.
Si tenemos el siguiente codigo :
```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="mystyle.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <title>aprende js</title>
</head>
<body>
    <button onclick="boton()">demo</button>

    <p id="demo"></p>
    <script src="app.js" async></script>
    
</body>
</html>```

y el js ponemos el codigo 👍 
```
function boton(){ 
    document.getElementById("demo").innerHTML = "Hello World!";
}
```

al precionar el boton aparecera esto :
