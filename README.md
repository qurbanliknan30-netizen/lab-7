<!DOCTYPE html>    tap 1
<html lang="az">
<head>
    <meta charset="UTF-8">
    <title>Kenan</title>
</head>

<body>

    <input type="text" id="text" placeholder="YAZ">
    <button onclick="goster()">Bas</button>

    <p id="son"></p>

    <script>

        function goster() {
            let a = document.getElementById("text").value;
            document.getElementById("son").textContent = a;
        }

    </script>

    </body>
    </html>
    

tap 2

<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <title>Salam</title>
</head>

<body>

    <input type="number" id="a">
    <input type="number" id="b">

    <button onclick="toplama()">+</button>
    <button onclick="cixma()">-</button>

    <p id="cavab"></p>

    <script>

        function toplama() {
            let a = Number(document.getElementById("a").value);
            let b = Number(document.getElementById("b").value);

            document.getElementById("cavab").textContent = a + b;
        }

        function cixma() {
            let a = Number(document.getElementById("a").value);
            let b = Number(document.getElementById("b").value);

            document.getElementById("cavab").textContent = a - b;
        }

    </script>

</body>
</html>
