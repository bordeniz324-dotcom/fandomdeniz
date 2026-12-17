# fandomdeniz
FandomDeniz - Oyunu Öğrenmen için en iyi yer.

<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FandomDeniz | Oyun Dünyası</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090914;color:white;font-family:Arial,sans-serif}
header{padding:22px 6%;background:#111124;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:15px;border-bottom:1px solid #292449}
.logo{font-size:25px;font-weight:900;color:#a78bfa}
nav a{color:white;text-decoration:none;margin:0 8px;font-size:14px}
.hero{text-align:center;padding:65px 15px;background:linear-gradient(135deg,#211044,#10102b,#092b49)}
.hero h1{font-size:42px;margin:10px}
.hero span{color:#a78bfa}
.hero p{color:#d0cce5}
.search{width:90%;max-width:500px;padding:15px;border-radius:12px;border:1px solid #7354c7;background:#17172c;color:white;font-size:16px;margin-top:20px}
main{padding:30px 6%}
h2{color:#c4a5ff}
.categories{display:flex;gap:10px;flex-wrap:wrap;margin:20px 0}
.categories button{background:#19182c;color:white;border:1px solid #55418c;padding:10px 16px;border-radius:20px;cursor:pointer}
.categories button:hover{background:#7042c4}
.games{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:16px}
.game{background:#17172a;border:1px solid #30264e;border-radius:15px;overflow:hidden;transition:.2s}
.game:hover{transform:translateY(-4px);border-color:#a78bfa}
.game img{width:100%;height:115px;object-fit:cover}
.game h3{margin:12px 12px 5px}
.game p{margin:5px 12px;color:#aaa;font-size:13px}
.game button{margin:10px 12px 14px;background:#7042c4;color:white;border:0;padding:9px 12px;border-radius:8px;cursor:pointer}
.news{margin-top:40px;padding:25px;background:#17172a;border-radius:15px}
footer{text-align:center;padding:30px;color:#999;background:#111124;margin-top:40px}
.hidden{display:none}
</style>
</head>
<body>
<header>
<div class="logo">🎮 FandomDeniz</div>
<nav>
<a href="#home">Ana Sayfa</a>
<a href="#games">Oyunlar</a>
<a href="#news">Haberler</a>
</nav>
</header>

<section class="hero" id="home">
<h1>OYUN DÜNYASINA <span>HOŞ GELDİN!</span></h1>
<p>En sevdiğin oyunlar, keşifler ve oyun haberleri burada.</p>
<input class="search" id="search" placeholder="🔎 Oyun ara..." oninput="filterGames()">
</section>

<main id="games">
<h2>🔥 Oyunları Keşfet</h2>
<div class="categories">
<button onclick="setCategory('all')">Tümü</button>
<button onclick="setCategory('Aksiyon')">Aksiyon</button>
<button onclick="setCategory('Macera')">Macera</button>
<button onclick="setCategory('Korku')">Korku</button>
<button onclick="setCategory('Yarış')">Yarış</button>
<button onclick="setCategory('Spor')">Spor</button>
<button onclick="setCategory('Simülasyon')">Simülasyon</button>
</div>

<div class="games" id="gameList">
<div class="game" data-name="Roblox" data-category="Macera">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/1569040/header.jpg" alt="Roblox">
<h3>Roblox</h3><p>Macera</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="Minecraft" data-category="Macera">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/1928870/header.jpg" alt="Minecraft">
<h3>Minecraft</h3><p>Macera</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="Fortnite" data-category="Aksiyon">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/1665460/header.jpg" alt="Fortnite">
<h3>Fortnite</h3><p>Aksiyon</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="GTA V" data-category="Aksiyon">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/271590/header.jpg" alt="GTA V">
<h3>GTA V</h3><p>Aksiyon</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="Rocket League" data-category="Spor">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/252950/header.jpg" alt="Rocket League">
<h3>Rocket League</h3><p>Spor</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="Forza Horizon 5" data-category="Yarış">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/1551360/header.jpg" alt="Forza Horizon 5">
<h3>Forza Horizon 5</h3><p>Yarış</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="The Sims 4" data-category="Simülasyon">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/1222670/header.jpg" alt="The Sims 4">
<h3>The Sims 4</h3><p>Simülasyon</p><button onclick="favorite(this)">♡ Favori</button>
</div>
<div class="game" data-name="Phasmophobia" data-category="Korku">
<img src="https://cdn.cloudflare.steamstatic.com/steam/apps/739630/header.jpg" alt="Phasmophobia">
<h3>Phasmophobia</h3><p>Korku</p><button onclick="favorite(this)">♡ Favori</button>
</div>
</div>

<section class="news" id="news">
<h2>📰 Oyun Dünyası</h2>
<p>En yeni oyun haberleri ve güncellemeleri yakında burada!</p>
<p>FandomDeniz ile oyun dünyasını keşfet.</p>
</section>
</main>

<footer>
<p>© 2026 FandomDeniz</p>
<p>Oyun tutkunlarının buluşma noktası 🎮</p>
</footer>

<script>
let category="all";
function filterGames(){
const q=document.getElementById("search").value.toLowerCase();
document.querySelectorAll(".game").forEach(g=>{
const matchName=g.dataset.name.toLowerCase().includes(q);
const matchCategory=category==="all"||g.dataset.category===category;
g.classList.toggle("hidden",!(matchName&&matchCategory));
});
}
function setCategory(c){category=c;filterGames();}
function favorite(btn){
btn.textContent=btn.textContent.includes("Favori")?"♥ Favorilerde":"♡ Favori";
}
</script>
</body>
</html>
