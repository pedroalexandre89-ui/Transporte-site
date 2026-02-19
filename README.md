# Transporte-site
About Projeto de site responsivo  de transporte mobile, desenvolvido para praticar HTML, CSS e boas práticas de desenvolvimento web.
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="./styles2.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,700;1,700&family=Poppins:wght@300;400;500;600;700;800;900&display=swap"
        rel="stylesheet">
    <title>Wide coverage location</title>
</head>

<body>
    <header>
        <a class="link-header1"> Products</a>
        <a class="link-header2"> Company </a>
        <a class="link-header3"> Blog</a>
        <a class="link-header4"> Loguin</a>
        <button class="button-header"> Sign up</button>
    </header>

    <main>
        <img src="./Projeto 2.png" alt="Wide-coverage-location" class="img-logo">

        <section>
            <h1>Wide coverage location</h1>

            <p>Shared rides, There’s lots to do in your city,
                and we’ve got the rides to help you enjoy it all.
                And they’re all available right from your app.
            </p>
            <button class="button-main">Learn more</button>
        </section>
    </main>
</body>
</html>
# codigo css

* {
    font-family: 'Poppins', sans-serif;
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

header {
    margin: 44px 0 144px 76px;
}

.link-header1 {
    width: 87px;
    height: 20px;
    margin-top: 47px;
    margin-left: 42px;
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
}

.link-header2 {
    width: 79px;
    height: 21px;
    margin-top: 47px;
    margin-left: 42px;
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
}

.link-header3 {
    width: 37px;
    height: 21px;
    margin-top: 47px;
    margin-left: 42px;
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
}

.link-header4 {
    width: 47px;
    height: 21px;
    margin-top: 47px;
    margin-left: 42px;
    font-weight: 400;
    font-size: 14px;
    line-height: 20px;
}

.button-header {

    background: #6FBF44;
    width: 124px;
    height: 51px;
    cursor: pointer;
    border-radius: 10.5px;
    border: none;
    font-weight: 600px;
    font-size: 14px;
    line-height: 20px;
    margin-top: 32px;
    margin-left: 42px;
    width: 124px;
}

.img-logo {
    width: 595px;
    height: 500px;
    margin-left: 121px;
    display: inline-block;
}

section {
    display: inline-block;
    margin-left: 86px;
}

h1 {
    font-weight: 700;
    font-size: 62px;
    line-height: 82px;
    color: #161A49;
    width: 582px;
    height: 164px;
}

p {
    font-weight: 400;
    font-size: 24px;
    line-height: 29px;
    width: 493px;
    color: #4B505A;
    margin-top: 32px;
    margin-bottom: 65px;
}

.button-main {
    width: 112px;
    height: 27px;
    color: #6FBF44;
    border: none;
    cursor: pointer;
    font-weight: 500;
    font-size: 18px;
    line-height: 100%;
}
