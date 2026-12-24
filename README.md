<!DOCTYPE html>
<html>
<head>
<title>UP Board Result 2026</title>

<style>
body{
font-family:Arial;
text-align:center;
background:#f2f2f2;
}

.box{
margin-top:100px;
background:white;
padding:20px;
border-radius:10px;
width:320px;
margin-left:auto;
margin-right:auto;
box-shadow:0 0 10px gray;
}

button{
background:green;
color:white;
padding:10px 20px;
font-size:18px;
border:none;
border-radius:5px;
}

.result{
margin-top:20px;
background:#e8ffe8;
padding:15px;
border-radius:8px;
display:none;
}
</style>

</head>

<body>

<div class="box">

<h2>UP Board Result 2026</h2>

<input type="text" id="roll" placeholder="Roll Number">

<br><br>

<button onclick="showResult()">Check Result</button>

<div class="result" id="resultBox">

<h3>Result</h3>
<p>Name: Shivam Rajbhar</p>
<p>Hindi: 78</p>
<p>English: 72</p>
<p>Math: 80</p>
<p>Science: 75</p>
<p>Status: PASS</p>

</div>

</div>

<script>
function showResult(){
var roll=document.getElementById("roll").value;

if(roll==""){
alert("Roll Number डालें");
}
else{
document.getElementById("resultBox").style.display="block";
}
}
</script>

</body>
</html>
