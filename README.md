# test-4
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>URL Shortener</title>
<style>
body{
    font-family:Arial,sans-serif;
    background:#f4f4f4;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}
.container{
    background:#fff;
    padding:20px;
    border-radius:10px;
    width:350px;
    text-align:center;
    box-shadow:0 0 10px rgba(0,0,0,.2);
}
input{
    width:90%;
    padding:10px;
    margin:10px 0;
}
button{
    padding:10px 20px;
    cursor:pointer;
}
#result{
    margin-top:15px;
    word-wrap:break-word;
}
</style>
</head>
<body>

<div class="container">
<h2>URL Shortener</h2>

<input type="text" id="url" placeholder="Enter URL">
<br>
<button onclick="shortenURL()">Shorten</button>

<div id="result"></div>
</div>

<script>
async function shortenURL() {

    const originalUrl = document.getElementById("url").value;

    const response = await fetch("http://localhost:3000/shorten", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({ originalUrl })
    });

    const data = await response.json();

    document.getElementById("result").innerHTML =
        `<a href="${data.shortUrl}" target="_blank">${data.shortUrl}</a>`;
}
</script>

</body>
</html>
