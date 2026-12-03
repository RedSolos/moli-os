# Onduleur Fronius (Datamanager, Solar API v1)

- API HTTP locale du Datamanager, sans authentification et sans aucune écriture : trois `GET`
  (`GetPowerFlowRealtimeData.fcgi` toutes les 10 s, `GetInverterInfo.cgi` chaque minute,
  `GetLoggerInfo.cgi` chaque heure). Identité : l'identifiant du Datamanager (`UniqueID`).
- Réutilisé : la documentation publique de la Solar API v1, recoupée avec l'intégration
  `fronius` de Home Assistant. Aucun code copié.
- `fixtures/` : capturées sur une vraie carte Datamanager 2.4E (logiciel 3.34.1-5), décembre
  2026, **de nuit** (onduleur en démarrage, puissance 0, code 307) ; identifiants et nom
  remplacés.
- Points : `power` (W), `energy`, `energy_today`, `energy_year` (kWh), `status`, `error_code`.
  `energy` est le compteur `solar` de `[energy]`, `power` sa puissance.
- Lecture seule. Un seul onduleur (le n° 1). Ni réseau ni conso de la maison (`P_Grid`,
  `P_Load`), qui demandent un Fronius Smart Meter ; ni batterie.
- Reste : une capture de jour ; un onduleur n° 2 ; un Smart Meter Fronius (jamais vus).
