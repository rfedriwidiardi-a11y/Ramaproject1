# Ramaproject1
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Monitoring Kinerja Karyawan</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/emailjs-com@3/dist/email.min.js"></script>
<style>
body{
  font-family:Arial, sans-serif;
  background:linear-gradient(135deg,#1e3c72,#2a5298);
  color:#fff;
  padding:20px;
}
.container{
  max-width:1100px;
  margin:auto;
  background:#111;
  padding:20px;
  border-radius:12px;
  box-shadow:0 0 20px rgba(0,0,0,.6);
}
h1{text-align:center}
table{
  width:100%;
  border-collapse:collapse;
  margin-top:15px;
}
th,td{
  border:1px solid #444;
  padding:8px;
  text-align:center;
}
th{background:#222}
input{
  width:100%;
  padding:5px;
  background:#000;
  color:#fff;
  border:1px solid #555;
}
button{
  padding:10px 15px;
  border:none;
  border-radius:6px;
  background:#00c6ff;
  cursor:pointer;
  font-weight:bold;
}
button:hover{background:#00aaff}
.notif{
  margin-top:15px;
  background:#300;
  padding:10px;
  border-radius:8px;
}
canvas{margin-top:20px}
</style>
</head>

<body>
<div class="container">
<h1>Monitoring Kinerja Karyawan</h1>

<button onclick="tambahBaris()">➕ Tambah Karyawan</button>

<table id="tabel">
<tr>
<th>Nama</th>
<th>Email</th>
<th>Target</th>
<th>Output</th>
<th>%</th>
</tr>
</table>

<br>
<button onclick="updateData()">UPDATE & CEK</button>

<div id="notif" class="notif"></div>

<canvas id="grafik"></canvas>
</div>

<script>
// Inisialisasi EmailJS
emailjs.init('FXF4s7JlMUYeHI6j0'); // ganti dengan Public Key EmailJS

let chart;

// Load data dari LocalStorage saat halaman dibuka
window.onload = function() {
  let data = localStorage.getItem('karyawanData');
  if(data){
    let arr = JSON.parse(data);
    arr.forEach(k => tambahBaris(k));
  }
  updateData();
}

function tambahBaris(karyawan = null){
  let t=document.getElementById("tabel");
  let r=t.insertRow();
  for(let i=0;i<5;i++){
    let c=r.insertCell();
    if(i<4){
      let input = document.createElement("input");
      if(karyawan){
        if(i==0) input.value = karyawan.nama;
        if(i==1) input.value = karyawan.email;
        if(i==2) input.value = karyawan.target;
        if(i==3) input.value = karyawan.output;
      }
      c.appendChild(input);
    } else {
      c.innerText = karyawan ? ((karyawan.target>0)?((karyawan.output/karyawan.target)*100).toFixed(1):0) + "%" : "0%";
    }
  }
}

function updateData() {
  let t = document.getElementById("tabel");
  let notif = [];
  let karyawanArr = [];

  for (let i = 1; i < t.rows.length; i++) {
    let nama = t.rows[i].cells[0].children[0].value.trim();
    let email = t.rows[i].cells[1].children[0].value.trim();
    let target = parseFloat(t.rows[i].cells[2].children[0].value.replace(',', '.')) || 0;
    let output = parseFloat(t.rows[i].cells[3].children[0].value.replace(',', '.')) || 0;
    karyawanArr.push({ nama, email, target, output });
  }

  karyawanArr.sort((a, b) => {
    let pA = a.target>0?(a.output/a.target)*100:0;
    let pB = b.target>0?(b.output/b.target)*100:0;
    return pB - pA;
  });

  while (t.rows.length > 1) t.deleteRow(1);

  karyawanArr.forEach((karyawan,index)=>{
    let r=t.insertRow();
    let cells=[];
    for(let i=0;i<5;i++) cells.push(r.insertCell());

    let inputNama=document.createElement("input"); inputNama.value=karyawan.nama; cells[0].appendChild(inputNama);
    let inputEmail=document.createElement("input"); inputEmail.value=karyawan.email; cells[1].appendChild(inputEmail);
    let inputTarget=document.createElement("input"); inputTarget.value=karyawan.target; cells[2].appendChild(inputTarget);
    let inputOutput=document.createElement("input"); inputOutput.value=karyawan.output; cells[3].appendChild(inputOutput);

    let tVal=parseFloat(inputTarget.value.replace(',', '.'))||0;
    let oVal=parseFloat(inputOutput.value.replace(',', '.'))||0;
    let persen = tVal>0?((oVal/tVal)*100).toFixed(1):0;
    cells[4].innerText = persen+"%";

    if(persen<=50){
      notif.push(`⚠️ ${karyawan.nama||"Karyawan "+(index+1)} (${karyawan.email}) di bawah 50%`);
      emailjs.send('service_jfp4hw8','template_pgfl63e',{
        nama:karyawan.nama,
        persen:persen,
        email_info:karyawan.email
      })
      .then(res=>console.log('Email notifikasi terkirim'))
      .catch(err=>console.error('Gagal kirim email',err));
    }
  });

  localStorage.setItem('karyawanData',JSON.stringify(karyawanArr));

  let labels=karyawanArr.map(k=>k.nama||"Karyawan");
  let values=karyawanArr.map(k=>{
    let tVal=parseFloat(k.target)||0;
    let oVal=parseFloat(k.output)||0;
    return tVal>0?((oVal/tVal)*100).toFixed(1):0;
  });
  tampilGrafik(labels,values);

  document.getElementById("notif").innerHTML=
    notif.length ? "<b>Notifikasi:</b><br>"+notif.join("<br>") : "<b>✅ Semua karyawan di atas 50%</b>";
}

function tampilGrafik(labels,values){
  if(chart) chart.destroy();
  chart=new Chart(document.getElementById("grafik"),{
    type:"bar",
    data:{ labels:labels, datasets:[{ label:"Persentase Kinerja", data:values, backgroundColor:"rgba(0,198,255,0.6)" }] },
    options:{ scales:{ y:{ beginAtZero:true, max:100 } } }
  });
}
</script>
</body>
</html>
