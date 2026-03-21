<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flores Amarillas</title>
    <style>
        body {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #f0f9e8;
        }

        /* Contenedor de cada flor */
        .flor {
            position: relative;
            margin: 20px;
        }

        /* Pétalos */
        .petalo {
            position: absolute;
            width: 60px;
            height: 100px;
            border-radius: 50%;
            background-color: #ffd700;
            opacity: 0.9;
        }

        /* Posicionamiento de los pétalos */
        .petalo-1 { top: -50px; left: 20px; transform: rotate(0deg); }
        .petalo-2 { top: -20px; left: 70px; transform: rotate(45deg); }
        .petalo-3 { top: 30px; left: 70px; transform: rotate(90deg); }
        .petalo-4 { top: 60px; left: 20px; transform: rotate(135deg); }
        .petalo-5 { top: 30px; left: -30px; transform: rotate(180deg); }
        .petalo-6 { top: -20px; left: -30px; transform: rotate(225deg); }

        /* Centro de la flor */
        .centro {
            position: relative;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: #ff8c00;
            z-index: 1;
            top: 20px;
            left: 20px;
        }

        /* Tallo */
        .tallo {
            width: 10px;
            height: 150px;
            background-color: #2e8b57;
            position: relative;
            top: 20px;
            left: 35px;
        }

        /* Hoja */
        .hoja {
            position: absolute;
            width: 30px;
            height: 20px;
            border-radius: 60% 0 60% 0;
            background-color: #3cb371;
            left: -15px;
            top: 50px;
            transform: rotate(-30deg);
        }
    </style>
</head>
<body>
    <div class="flor">
        <div class="petalo petalo-1"></div>
        <div class="petalo petalo-2"></div>
        <div class="petalo petalo-3"></div>
        <div class="petalo petalo-4"></div>
        <div class="petalo petalo-5"></div>
        <div class="petalo petalo-6"></div>
        <div class="centro"></div>
        <div class="tallo">
            <div class="hoja"></div>
        </div>
    </div>

    <div class="flor">
        <div class="petalo petalo-1"></div>
        <div class="petalo petalo-2"></div>
        <div class="petalo petalo-3"></div>
        <div class="petalo petalo-4"></div>
        <div class="petalo petalo-5"></div>
        <div class="petalo petalo-6"></div>
        <div class="centro"></div>
        <div class="tallo">
            <div class="hoja"></div>
        </div>
    </div>

    <div class="flor">
        <div class="petalo petalo-1"></div>
        <div class="petalo petalo-2"></div>
        <div class="petalo petalo-3"></div>
        <div class="petalo petalo-4"></div>
        <div class="petalo petalo-5"></div>
        <div class="petalo petalo-6"></div>
        <div class="centro"></div>
        <div class="tallo">
            <div class="hoja"></div>
        </div>
    </div>
</body>
</html>
