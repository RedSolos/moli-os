# Onboarding : onduleur Fronius (Datamanager)

1. Demander l'adresse IP du Datamanager (de préférence réservée dans la box). Vérifier que
   `http://<ip>/solar_api/GetAPIVersion.cgi` répond `"APIVersion" : 1`. Sinon (vu sur des
   Symo GEN24), activer la « Solar API » dans l'interface web de l'onduleur.
2. Déclarer `kind = "profile"`, `profile = "fronius"`, `host = "<ip>"` ;
   `moli-os check-config`, redémarrer.
3. Tester : `energy` a une valeur (le total produit depuis la pose, en kWh) ; de jour, `power`
   suit l'appli Fronius. La nuit, `power` vaut 0 et `status` « démarrage » : c'est normal.
4. Dans `[energy]`, un compteur `role = "solar"` avec `point = "<instance>:<id>/energy"`
   (l'identifiant exact se lit dans le tableau de bord) et `power = "<instance>:<id>/power"`.
   L'historique de Home Assistant se reprend avec `tools/home-assistant/ha-energy-export.py`.
