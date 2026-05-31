# kad-doa-selamat
<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jemputan Doa Selamat</title>
<style>
body{
    font-family: Arial, sans-serif;
    background:#f5f5f5;
    padding:20px;
}
.kad{
    max-width:700px;
    margin:auto;
    background:white;
    padding:20px;
    border-radius:15px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}
h1,h2{
    text-align:center;
}
input{
    width:100%;
    padding:10px;
    margin-top:10px;
}
button{
    width:100%;
    padding:10px;
    margin-top:10px;
    background:green;
    color:white;
    border:none;
}
ul{
    padding-left:20px;
}
</style>
</head>
<body>
<div class="kad">
<h1>Majlis Doa Selamat</h1>
<p>
Dengan segala hormatnya menjemput tuan/puan hadir ke majlis doa selamat kami.
</p>
<h2>Maklumat Majlis</h2>
<p><b>Tarikh:</b> 20 Jun 2026</p>
<p><b>Masa:</b> 8.00 malam</p>
<p><b>Lokasi:</b> No 10, Jalan Melati, Kuala Lumpur</p>
<h2>Atur Cara</h2>
<ul>
<li>7.30 PM - Ketibaan Tetamu</li>
<li>8.00 PM - Bacaan Yasin</li>
<li>8.30 PM - Doa Selamat</li>
<li>9.00 PM - Jamuan Makan</li>
</ul>
<h2>Lokasi</h2>
<iframe
src="https://maps.google.com/maps?q=Kuala%20Lumpur&output=embed"
width="100%"
height="300">
</iframe>
<h2>RSVP Kehadiran</h2>
<input type="text" id="nama" placeholder="Masukkan nama">
<button onclick="tambahNama()">
Sahkan Kehadiran
</button>
<h3>Senarai Kehadiran</h3>
<ul id="senarai"></ul>
</div>
<script>
function tambahNama(){
let nama = document.getElementById("nama").value;
if(nama==""){
alert("Sila masukkan nama");
return;
}
let item = document.createElement("li");
item.textContent = nama;
document.getElementById("senarai").appendChild(item);
document.getElementById("nama").value="";
}
</script>
</body>
</html>
