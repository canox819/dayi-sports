<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Dayı Sports</title>
</head>
<body style="background:#111;color:white;text-align:center">

<h1>⚽ Son Maçlar</h1>
<div id="matches"></div>

<script>
fetch("https://www.thesportsdb.com/api/v1/json/1/eventspastleague.php?id=4328")
.then(res => res.json())
.then(data => {
  let html = "";

  data.events.slice(0,5).forEach(match => {
    html += `
      <div style="background:#222;margin:10px;padding:15px;border-radius:10px;">
        <h3>${match.strEvent}</h3>
        <p>Skor: ${match.intHomeScore} - ${match.intAwayScore}</p>
        <p>Tarih: ${match.dateEvent}</p>
      </div>
    `;
  });

  document.getElementById("matches").innerHTML = html;
});
</script>

</body>
</html>
<h1>🔥 Dayı Sports</h1>

<div class="box">
<h2>Galatasaray vs Fenerbahçe</h2>
<p>Saat: 20:00</p>
<button onclick="alert('Yakında aktif olacak!')">
Canlı İzle
</button>
</div>

</body>
</html>
