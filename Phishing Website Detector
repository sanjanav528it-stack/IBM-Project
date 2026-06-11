<!DOCTYPE html>
<html>
<head>
<title>PhishGuard Detector</title>
<style>
body{
    font-family:Arial;
    background:#eef2ff;
    text-align:center;
    padding:40px;
}

.container{
    background:white;
    padding:25px;
    border-radius:15px;
    max-width:600px;
    margin:auto;
}

input{
    width:80%;
    padding:12px;
}

button{
    padding:12px 20px;
    margin-top:10px;
}

#result{
    margin-top:20px;
    font-size:20px;
    font-weight:bold;
}

ul{
    text-align:left;
}
</style>
</head>
<body>

<div class="container">
<h1>🛡️ PhishGuard Detector</h1>

<input type="text" id="url"
placeholder="Enter Website URL">

<br><br>

<button onclick="checkURL()">
Scan Website
</button>

<div id="result"></div>
<div id="details"></div>

</div>

<script>

function checkURL(){

let url =
document.getElementById("url")
.value.trim();

let risk = 0;
let reasons = [];

if(url.length > 70){
    risk += 20;
    reasons.push("Long URL detected");
}

if(url.includes("@")){
    risk += 25;
    reasons.push("@ symbol found");
}

if(url.includes("-")){
    risk += 10;
    reasons.push("Hyphen detected");
}

if(!url.startsWith("https://")){
    risk += 20;
    reasons.push("HTTPS not used");
}

if((url.match(/\./g)||[]).length > 3){
    risk += 15;
    reasons.push("Too many subdomains");
}

let result =
document.getElementById("result");

let details =
document.getElementById("details");

if(risk >= 50){
    result.innerHTML =
    "⚠️ High Risk Website";
}
else if(risk >= 25){
    result.innerHTML =
    "🟡 Medium Risk Website";
}
else{
    result.innerHTML =
    "✅ Low Risk Website";
}

details.innerHTML =
"<h3>Analysis Report</h3><ul>" +
reasons.map(r=>"<li>"+r+"</li>").join("") +
"</ul>";

}

</script>

</body>
</html>
