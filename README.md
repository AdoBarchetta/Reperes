index.html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Repères">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Mes repères</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<style>
  html,body{height:100%;margin:0;font-family:system-ui,-apple-system,sans-serif}
  #map{position:absolute;inset:0}
  .bar{position:absolute;z-index:1000;left:8px;right:8px;bottom:calc(8px + env(safe-area-inset-bottom,0px));display:flex;gap:6px;flex-wrap:wrap;justify-content:center}
  .bar button{border:0;border-radius:22px;padding:11px 14px;font-size:15px;background:#fff;color:#111;box-shadow:0 2px 8px #0005;cursor:pointer}
  .bar button.on{background:#c0392b;color:#fff}
  .pin{width:22px;height:22px;border-radius:50% 50% 50% 0;transform:rotate(-45deg);border:2px solid #fff;box-shadow:0 1px 4px #0006}
  .f{display:flex;flex-direction:column;gap:6px;min-width:190px}
  .f input,.f select,.f textarea{font:inherit;padding:6px;border:1px solid #bbb;border-radius:6px}
  .f .row{display:flex;gap:6px}.f .row button{flex:1;padding:8px;border:0;border-radius:6px;font:inherit;cursor:pointer}
  .ok{background:#27ae60;color:#fff}.del{background:#eee;color:#c0392b}
  #list{position:absolute;z-index:1001;left:0;right:0;bottom:0;max-height:55%;overflow:auto;background:#fff;color:#111;border-radius:14px 14px 0 0;box-shadow:0 -2px 12px #0006;padding:12px 14px calc(70px + env(safe-area-inset-bottom,0px));display:none}
  #list .it{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid #eee;cursor:pointer}
  #list .dot{width:12px;height:12px;border-radius:50%;flex:none}
  #hint{position:absolute;z-index:1000;top:10px;left:50%;transform:translateX(-50%);background:#c0392b;color:#fff;padding:8px 14px;border-radius:20px;display:none;font-size:14px}
</style>
</head>
<body>
<div id="map"></div>
<div id="hint">Touche la carte pour poser le repère</div>
<div id="list"></div>
<div class="bar">
  <button id="bAdd">📍 Poser</button>
  <button id="bLoc">🎯 Ma position</button>
  <button id="bList">☰ Liste</button>
  <button id="bMore">⋯</button>
</div>
<input type="file" id="file" accept=".json,application/json" hidden>
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<script>
const KEY = 'reperes-v1';
const CATS = {
  chasse: {l:'Chasse', c:'#c0392b'},
  balade: {l:'Balade', c:'#2e86de'},
  spot:   {l:'Spot',   c:'#27ae60'},
  autre:  {l:'Autre',  c:'#8e44ad'}
};
let data = [];
try { data = JSON.parse(localStorage.getItem(KEY)) || []; } catch(e) {}
const save = () => { try { localStorage.setItem(KEY, JSON.stringify(data)); } catch(e) {} };

const map = L.map('map', {zoomControl:false}).setView([42.4, 9.15], 9);
const plan = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {maxZoom:19, attribution:'© OpenStreetMap'});
const sat = L.tileLayer('https://data.geopf.fr/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=ORTHOIMAGERY.ORTHOPHOTOS&STYLE=normal&TILEMATRIXSET=PM&FORMAT=image/jpeg&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}', {maxZoom:20, maxNativeZoom:19, attribution:'© IGN'});
const esri = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {maxZoom:20, maxNativeZoom:17, attribution:'Imagery © Esri'});
plan.addTo(map);
L.control.layers({'Plan': plan, 'Satellite IGN': sat, 'Satellite Esri': esri}, null, {position:'topright'}).addTo(map);
L.control.zoom({position:'topleft'}).addTo(map);

const markers = {};
const icon = cat => L.divIcon({
  className:'', iconSize:[22,22], iconAnchor:[11,22], popupAnchor:[0,-22],
  html:'<div class="pin" style="background:'+(CATS[cat]||CATS.autre).c+'"></div>'
});

function el(tag, props, ...kids) {
  const e = document.createElement(tag);
  Object.assign(e, props || {});
  kids.forEach(k => e.append(k));
  return e;
}

function form(item) {
  const name = el('input', {value:item.name||'', placeholder:'Nom du repère'});
  const cat = el('select');
  Object.entries(CATS).forEach(([k,v]) => cat.append(el('option', {value:k, textContent:v.l, selected:k===item.cat})));
  const note = el('textarea', {value:item.note||'', placeholder:'Note', rows:3});
  const ok = el('button', {className:'ok', textContent:'Enregistrer'});
  const del = el('button', {className:'del', textContent:'Supprimer'});
  ok.onclick = () => {
    item.name = name.value.trim() || 'Sans nom';
    item.cat = cat.value; item.note = note.value;
    save(); markers[item.id].setIcon(icon(item.cat)); markers[item.id].closePopup(); renderList();
  };
  del.onclick = () => {
    if (!confirm('Supprimer ce repère ?')) return;
    map.removeLayer(markers[item.id]); delete markers[item.id];
    data = data.filter(d => d.id !== item.id); save(); renderList();
  };
  return el('div', {className:'f'}, name, cat, note, el('div', {className:'row'}, ok, del));
}

function addMarker(item) {
  const m = L.marker([item.lat, item.lng], {icon:icon(item.cat), draggable:true}).addTo(map);
  m.bindPopup(() => form(item));
  m.on('dragend', () => { const p = m.getLatLng(); item.lat = p.lat; item.lng = p.lng; save(); });
  markers[item.id] = m;
  return m;
}
data.forEach(addMarker);
if (data.length) map.fitBounds(L.latLngBounds(data.map(d => [d.lat, d.lng])).pad(0.2), {maxZoom:15});

// Poser un repère
let adding = false;
const bAdd = document.getElementById('bAdd'), hint = document.getElementById('hint');
function setAdding(v) { adding = v; bAdd.classList.toggle('on', v); hint.style.display = v ? 'block' : 'none'; }
bAdd.onclick = () => setAdding(!adding);
map.on('click', e => {
  if (!adding) return;
  setAdding(false);
  const item = {id: Date.now().toString(36), lat:e.latlng.lat, lng:e.latlng.lng, name:'', cat:'spot', note:''};
  data.push(item); save(); addMarker(item).openPopup(); renderList();
});

// Ma position
let me = null;
document.getElementById('bLoc').onclick = () => {
  if (!navigator.geolocation) return alert('Ce navigateur ne gère pas la géolocalisation.');
  if (!window.isSecureContext) alert('Page non sécurisée (' + location.protocol + '). Le navigateur va probablement refuser la position : il faut ouvrir l\'appli depuis une adresse https://.');
  navigator.geolocation.getCurrentPosition(p => {
    const ll = L.latLng(p.coords.latitude, p.coords.longitude);
    if (me) map.removeLayer(me);
    me = L.circleMarker(ll, {radius:8, color:'#fff', weight:3, fillColor:'#2e86de', fillOpacity:1}).addTo(map);
    map.setView(ll, 16);
  }, err => {
    const m = {1:'Accès refusé : autorise la localisation pour ce site/navigateur dans les réglages (ou page non sécurisée).', 2:'Position introuvable : active le GPS / la localisation de l\'appareil.', 3:'Délai dépassé : réessaie à découvert.'};
    alert((m[err.code] || 'Erreur inconnue') + '\n(' + err.message + ')');
  }, {enableHighAccuracy:true, timeout:15000, maximumAge:10000});
};

// Liste
const list = document.getElementById('list');
function renderList() {
  list.replaceChildren(el('b', {textContent: data.length + ' repère' + (data.length > 1 ? 's' : '')}));
  data.forEach(d => {
    const row = el('div', {className:'it'},
      el('span', {className:'dot', style:'background:'+(CATS[d.cat]||CATS.autre).c}),
      el('span', {textContent:d.name || 'Sans nom'}));
    row.onclick = () => { list.style.display = 'none'; map.setView([d.lat, d.lng], Math.max(map.getZoom(), 15)); markers[d.id].openPopup(); };
    list.append(row);
  });
}
renderList();
document.getElementById('bList').onclick = () => { list.style.display = list.style.display === 'block' ? 'none' : 'block'; };

// Export / import
function download(name, text, type) {
  const a = el('a', {href:URL.createObjectURL(new Blob([text], {type})), download:name});
  document.body.append(a); a.click(); a.remove();
}
const esc = s => String(s).replace(/[<>&"']/g, c => ({'<':'&lt;','>':'&gt;','&':'&amp;','"':'&quot;',"'":'&apos;'}[c]));
const file = document.getElementById('file');
document.getElementById('bMore').onclick = () => {
  const c = prompt('1 = Exporter (JSON)\n2 = Exporter (GPX, pour GPS/Garmin)\n3 = Importer un JSON');
  if (c === '1') download('reperes.json', JSON.stringify(data, null, 2), 'application/json');
  else if (c === '2') {
    const w = data.map(d => '<wpt lat="'+d.lat+'" lon="'+d.lng+'"><name>'+esc(d.name)+'</name><desc>'+esc(d.note||'')+'</desc></wpt>').join('\n');
    download('reperes.gpx', '<?xml version="1.0" encoding="UTF-8"?>\n<gpx version="1.1" creator="Mes reperes" xmlns="http://www.topografix.com/GPX/1/1">\n'+w+'\n</gpx>', 'application/gpx+xml');
  } else if (c === '3') file.click();
};
file.onchange = async () => {
  try {
    const arr = JSON.parse(await file.files[0].text());
    arr.forEach(d => {
      if (typeof d.lat !== 'number' || typeof d.lng !== 'number' || data.some(x => x.id === d.id)) return;
      const item = {id:String(d.id || Date.now().toString(36)+Math.random()), lat:d.lat, lng:d.lng, name:String(d.name||''), cat:CATS[d.cat]?d.cat:'autre', note:String(d.note||'')};
      data.push(item); addMarker(item);
    });
    save(); renderList();
  } catch(e) { alert('Fichier invalide.'); }
  file.value = '';
};
</script>
</body>
</html>