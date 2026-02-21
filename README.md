<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Best Player - Tournoi eFootball</title>
<style>
  body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f2f2f2; }
  header { background:#1a73e8; color:white; padding:20px; text-align:center; }
  h1 { margin:0; }
  section { padding:20px; max-width:800px; margin:auto; background:white; margin-top:20px; border-radius:8px; }
  input, button { padding:10px; margin:5px 0; width:100%; }
  table { width:100%; border-collapse: collapse; margin-top:10px; }
  th, td { border:1px solid #ccc; padding:8px; text-align:center; }
  th { background:#1a73e8; color:white; }
</style>
</head>
<body>

<header>
  <h1>The Best Player - Tournoi eFootball</h1>
  <p>8 joueurs | Matchs 6 min | Frais d'inscription : 5 000 GNF</p>
</header>

<section>
  <h2>Inscription</h2>
  <form id="registrationForm">
    <input type="text" id="name" placeholder="Nom complet" required>
    <input type="text" id="team" placeholder="Nom de l'équipe" required>
    <input type="text" id="idGame" placeholder="ID eFootball" required>
    <input type="text" id="phone" placeholder="Numéro WhatsApp" required>
    <input type="text" id="payment" placeholder="Preuve paiement (OM/MTN)" required>
    <button type="submit">S'inscrire</button>
  </form>
  <div id="playersList"></div>
</section>

<section>
  <h2>Groupes</h2>
  <table id="groupTable">
    <thead>
      <tr>
        <th>Groupe</th>
        <th>Joueur</th>
        <th>Points</th>
        <th>Buts</th>
      </tr>
    </thead>
    <tbody>
      <!-- Remplissage automatique -->
    </tbody>
  </table>
</section>

<section>
  <h2>Demi-finales & Finale</h2>
  <table id="finalsTable">
    <thead>
      <tr>
        <th>Match</th>
        <th>Joueur 1</th>
        <th>Score</th>
        <th>Joueur 2</th>
        <th>Score</th>
      </tr>
    </thead>
    <tbody>
      <!-- Remplissage automatique -->
    </tbody>
  </table>
</section>

<script>
let players = [];

const form = document.getElementById('registrationForm');
form.addEventListener('submit', function(e){
  e.preventDefault();
  if(players.length >= 8){
    alert("8 joueurs maximum atteints !");
    return;
  }
  const player = {
    name: document.getElementById('name').value,
    team: document.getElementById('team').value,
    idGame: document.getElementById('idGame').value,
    phone: document.getElementById('phone').value,
    payment: document.getElementById('payment').value,
    points:0,
    goals:0,
    group: players.length < 4 ? 'A' : 'B'
  };
  players.push(player);
  displayPlayers();
  form.reset();
});

function displayPlayers(){
  const tbody = document.getElementById('groupTable').querySelector('tbody');
  tbody.innerHTML = '';
  players.forEach(p => {
    tbody.innerHTML += `<tr>
      <td>${p.group}</td>
      <td>${p.name} (${p.team})</td>
      <td>${p.points}</td>
      <td>${p.goals}</td>
    </tr>`;
  });
}

// Exemple tableau Demi-finales et Finale
const finalsTbody = document.getElementById('finalsTable').querySelector('tbody');
for(let i=1;i<=3;i++){
  finalsTbody.innerHTML += `<tr>
    <td>${i===3?'Finale':'Demi-finale '+i}</td>
    <td>--</td><td>--</td>
    <td>--</td><td>--</td>
  </tr>`;
}
</script>

</body>
</html>
