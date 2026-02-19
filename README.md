<!DOCTYPE html>
<html>
<head>
<title>DM Tank Calculator</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {font-family: Arial; text-align:center; background:#e6f7ff; padding:20px;}
.box {background:white; padding:20px; border-radius:10px; max-width:350px; margin:auto; box-shadow:0 0 10px gray;}
input {width:90%; padding:8px; margin:10px 0;}
button {padding:10px 20px; background:#007bff; color:white; border:none; border-radius:5px;}
.result {margin-top:15px; font-weight:bold; color:green;}
</style>
</head>
<body>

<div class="box">
<h2>DM Tank Consumption</h2>

<input type="number" id="initial" placeholder="Initial Level (KL)">
<input type="number" id="final" placeholder="Final Level (KL)">

<button onclick="calc()">Calculate</button>

<div class="result" id="result"></div>
</div>

<script>
function calc(){
var i = parseFloat(document.getElementById("initial").value);
var f = parseFloat(document.getElementById("final").value);

if(isNaN(i) || isNaN(f)){
document.getElementById("result").innerHTML="Enter valid values";
return;
}

var consumption = i - f;
document.getElementById("result").innerHTML="Consumption = "+consumption.toFixed(2)+" KL";
}
</script>

</body>
</html>
