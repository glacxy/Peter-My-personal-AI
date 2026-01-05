<!DOCTYPE html>
<html>
<body>

<h4>Decimal to Binary, Octal, Hex</h4>

<input type="number" id="n" oninput="cvt()">

<p>Binary: <span id="b"></span></p>
<p>Octal: <span id="o"></span></p>
<p>Hex: <span id="h"></span></p>

<script>
function cvt(){
  let x = document.getElementById("n").value;
  if(x==="") return;

  x = parseInt(x);
  document.getElementById("b").innerHTML = x.toString(2);
  document.getElementById("o").innerHTML = x.toString(8);
  document.getElementById("h").innerHTML = x.toString(16).toUpperCase();
}
</script>

</body>
</html>