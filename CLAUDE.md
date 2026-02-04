Projet
App iOS native (SwiftUI) — météo contextuelle pour la pêche sportive. L'app ne montre pas juste la météo : elle répond à "Est-ce que les conditions sont bonnes pour pêcher ?" via un indice d'activité 5 étoiles.
Stack

SwiftUI, iOS 17+
Supabase Swift SDK (https://sutpbrxbjlikjxciiynh.supabase.co)
Open-Meteo API (gratuit, pas de clé API)
Pas de StoreKit, pas de push notifications pour v1

Table Supabase existante spots
id (uuid), name (text), region (text), lat (float), lon (float), sport (text), lang (text), created_at (timestamp)
Filtrer par sport = 'fishing' pour v1.
Fonctionnalités v1 — Pêche uniquement
Onboarding

Choix de langue (FR, EN, DE, ES, IT)
Sélection du sport (afficher les 5, mais seul "Pêche" est actif, les autres sont grisés "coming soon")
Ajout d'un premier spot (nom + recherche lieu / géolocalisation → lat, lon, region)

Dashboard

Liste des spots sauvegardés
Pour chaque spot : nom, région, indice 5 étoiles du moment, température actuelle, icône condition
Pull-to-refresh

Détail spot

Indice d'activité 5 étoiles (calcul ci-dessous)
Conditions actuelles : température, vent (vitesse + direction), pression atmosphérique, couverture nuageuse, humidité
Heures dorées (golden hours) : sunrise, sunset
Données solunar : périodes majeures et mineures du jour
Prévisions 7 jours avec indice quotidien

Gestion spots

Ajouter / modifier / supprimer un spot
Persister via Supabase

Indice d'activité Pêche — Algorithme
score = 0
if pression stable ou en hausse (delta ≥ 0 sur 3h) → +2
if période solunar majeure en cours ou <1h → +2  
if golden hour (±30min sunrise/sunset) → +1
if vent entre 8-20 km/h → +1
if couverture nuageuse > 70% → +1
if pression en baisse (delta < -2 sur 3h) → -1
if vent > 30 km/h → -1

étoiles = normalize(score, min: -2, max: 8) → 0 à 5
Calcul solunar
Calculer côté client à partir de lat/lon + date. Utiliser les éphémérides lunaires (moon transit, moonrise, moonset). Majeures = lune au zénith/nadir (~2h), mineures = lever/coucher de lune (~1h).
Open-Meteo endpoints

Current weather : https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,wind_speed_10m,wind_direction_10m,surface_pressure,cloud_cover,relative_humidity_2m
Forecast 7 jours : ajouter &daily=temperature_2m_max,temperature_2m_min,wind_speed_10m_max,cloud_cover_mean,surface_pressure_mean,sunrise,sunset
Pression historique (pour delta) : &hourly=surface_pressure&past_hours=6

Palette Pêche
Bleu nuit comme couleur dominante. Le PO validera les choix visuels — rester fonctionnel d'abord, UI sobre et lisible.
Langues
Utiliser des fichiers Localizable.strings dès le départ pour FR, EN, DE, ES, IT. Commencer avec FR + EN.
Principes

Fonctionnel d'abord, on itérera sur le design ensuite
Pas de choix visuels majeurs sans demander au PO
Code propre, architecture MVVM
À terme : ajouter de l'interprétation textuelle des conditions (ex: "Pression en hausse, les brochets devraient être actifs")

Webapp de référence
Le code de la webapp Next.js est sur https://github.com/MrQuew88/weather-wallpaper-v2 — s'en inspirer pour la logique métier mais ne pas porter le code JS directement.