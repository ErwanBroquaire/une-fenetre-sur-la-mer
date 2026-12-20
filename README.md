# Une fenêtre sur la mer

Affichage plein écran d’un flux vidéo HLS sur un Raspberry Pi, dès le démarrage, avec un environnement graphique minimal.

## Principe

```text
Flux HLS distant
      │
      ▼
vlc-restream.service — FFmpeg, remuxage sans transcodage (-c:v copy)
      │ MPEG-TS sur TCP 127.0.0.1:1234
      ▼
VLC — sortie GLES2 et décodage matériel DRM
      │
      ▼
Sortie HDMI en plein écran
```

Le remuxage FFmpeg évite le blocage observé avec la lecture HLS/fMP4 directe dans VLC. Il ne réencode pas la vidéo et reste peu coûteux en CPU.

Au démarrage :

1. NetworkManager connecte le Wi-Fi configuré.
2. `vlc-restream.service` ouvre le flux distant et expose le MPEG-TS local.
3. LightDM ouvre automatiquement la session `pi`.
4. Openbox démarre sans décorations superflues.
5. Le script `vlc-kiosk-session` attend le flux local, puis lance VLC en plein écran.
6. La mise en veille de l’écran est désactivée et le curseur est masqué après inactivité.

## Matériel et système testés

- Raspberry Pi 3 Model B Rev 1.2
- 4 cœurs Cortex-A53 à 1,2 GHz, environ 908 Mio de RAM
- Debian 12 Bookworm, architecture `arm64`
- Sortie HDMI en 1920×1080
- Wi-Fi `SFR_6708` en 2,4 GHz — la carte Wi-Fi de ce Pi ne prend pas en charge le 5 GHz

Une adaptation de la sortie vidéo peut être nécessaire sur un autre modèle de Raspberry Pi.

## Contenu du projet

```text
une-fenetre-sur-la-mer/
├── README.md
├── config/
│   ├── 50-vlc-kiosk.conf              Autologin et session LightDM
│   ├── packages.txt                   Paquets à installer
│   ├── SFR_6708.nmconnection.example  Modèle de profil Wi-Fi, sans secret
│   ├── vlc-kiosk-session              Script Openbox + VLC
│   ├── vlc-kiosk.desktop              Session X11 dédiée
│   └── vlc-restream.service           Service FFmpeg persistant
└── docs/
    ├── installation.md                Installation pas à pas
    └── depannage.md                   Diagnostic et résolution des problèmes
```

## Documentation

- [Installation](docs/installation.md)
- [Dépannage](docs/depannage.md)

## Sécurité et confidentialité

- **L’autologin de l’utilisateur `pi` est activé** : toute personne ayant accès physique à la machine arrive directement dans la session graphique.
- Le mot de passe Wi-Fi **n’est pas inclus** dans ce projet. Le fichier `config/SFR_6708.nmconnection.example` contient uniquement un emplacement à remplacer.
- Le flux MPEG-TS est exposé uniquement sur `127.0.0.1`, donc uniquement sur la machine locale.
- L’URL du flux HLS est présente dans `config/vlc-restream.service` pour permettre une installation reproductible.

## Messages généralement sans gravité

Sur l’installation de référence, les messages suivants peuvent apparaître sans empêcher la vidéo de fonctionner :

- `vlcpulse audio output error: PulseAudio server connection failure` : aucune sortie audio PulseAudio n’est configurée ; le flux utilisé est vidéo.
- `Openbox-Message: Unable to find a valid menu file` : le menu Openbox n’est pas nécessaire au mode kiosk.
- `Fragment sequence discontinuity detected` au démarrage du HLS : à surveiller seulement si la lecture ne démarre pas ou se fige ensuite.
