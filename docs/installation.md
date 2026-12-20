# Installation

## 1. Prérequis

- Raspberry Pi avec sortie HDMI et écran connecté.
- Raspberry Pi OS / Debian 12 Bookworm, architecture `arm64`.
- Utilisateur `pi` avec accès `sudo`.
- Connexion réseau fonctionnelle pour télécharger les paquets et le flux.
- Le présent dossier copié dans `/home/pi/une-fenetre-sur-la-mer`.

La configuration de référence a été validée sur un Raspberry Pi 3 Model B. L’autologin et les chemins utilisent l’utilisateur `pi`.

## 2. Installer les paquets

```bash
cd /home/pi/une-fenetre-sur-la-mer
sudo apt-get update
sudo xargs -a config/packages.txt apt-get install -y --no-install-recommends
```

Les paquets comprennent VLC, FFmpeg, LightDM, Openbox, Xorg, les outils X11 utiles au diagnostic, NetworkManager et `iproute2`.

## 3. Configurer le Wi-Fi persistant

### Méthode recommandée : saisie interactive du mot de passe

Si le profil `SFR_6708` n’existe pas encore :

```bash
sudo nmcli --ask device wifi connect 'SFR_6708' ifname wlan0 name 'SFR_6708'
```

Saisir le mot de passe lorsque `Password:` apparaît. Il ne sera pas affiché ni enregistré dans l’historique des commandes.

Dans tous les cas, activer la reconnexion automatique :

```bash
sudo nmcli connection modify 'SFR_6708' \
  connection.autoconnect yes \
  connection.autoconnect-priority 100
```

Vérifier :

```bash
nmcli -f connection.id,connection.autoconnect,connection.autoconnect-priority,802-11-wireless.ssid \
  connection show 'SFR_6708'
```

Résultat attendu : `connection.autoconnect: yes` et une priorité de `100`.

### Méthode alternative avec le modèle fourni

Le fichier `config/SFR_6708.nmconnection.example` est un modèle, **pas un profil utilisable tant que son emplacement de mot de passe n’a pas été remplacé**.

```bash
sudo install -m 600 config/SFR_6708.nmconnection.example \
  /etc/NetworkManager/system-connections/SFR_6708.nmconnection
sudo nano /etc/NetworkManager/system-connections/SFR_6708.nmconnection
```

Remplacer `REMPLACER_PAR_LE_MOT_DE_PASSE_WIFI`, enregistrer, puis :

```bash
sudo chmod 600 /etc/NetworkManager/system-connections/SFR_6708.nmconnection
sudo nmcli connection load /etc/NetworkManager/system-connections/SFR_6708.nmconnection
```

Ne pas committer le fichier contenant le vrai mot de passe.

## 4. Installer les fichiers de configuration

Toujours depuis le dossier du projet :

```bash
cd /home/pi/une-fenetre-sur-la-mer

sudo install -m 755 config/vlc-kiosk-session /usr/local/bin/vlc-kiosk-session
sudo install -m 644 config/vlc-kiosk.desktop /usr/share/xsessions/vlc-kiosk.desktop

sudo install -d -m 755 /etc/lightdm/lightdm.conf.d
sudo install -m 644 config/50-vlc-kiosk.conf \
  /etc/lightdm/lightdm.conf.d/50-vlc-kiosk.conf

sudo install -m 644 config/vlc-restream.service \
  /etc/systemd/system/vlc-restream.service
```

Rôles des fichiers :

- `vlc-kiosk-session` : désactive la veille, démarre Openbox, attend le port local `1234`, puis lance VLC en plein écran.
- `vlc-kiosk.desktop` : déclare la session X11 `vlc-kiosk`.
- `50-vlc-kiosk.conf` : configure l’autologin de `pi` et la session `vlc-kiosk`.
- `vlc-restream.service` : transforme le HLS distant en MPEG-TS local sans réencodage.

## 5. Activer les services et le démarrage graphique

```bash
sudo systemctl daemon-reload
sudo systemctl enable vlc-restream.service lightdm.service
sudo systemctl set-default graphical.target
```

Vérifier :

```bash
systemctl get-default
systemctl is-enabled vlc-restream.service lightdm.service
```

Résultats attendus : `graphical.target`, puis `enabled` pour les deux services.

## 6. Redémarrer

```bash
sudo systemctl reboot
```

Séquence attendue :

1. connexion Wi-Fi automatique ;
2. démarrage de FFmpeg et ouverture du port local `1234` ;
3. ouverture automatique de la session `pi` ;
4. affichage de VLC en plein écran avec le flux vidéo.

Pour tester sans redémarrer tout le Pi :

```bash
sudo systemctl restart vlc-restream.service
sudo systemctl restart lightdm.service
```

## 7. Vérifications après démarrage

```bash
systemctl is-active vlc-restream.service lightdm.service
ss -ltnp | grep ':1234'
ss -tnp | grep ':1234'
nmcli device status
tail -n 50 /home/pi/.xsession-errors
```

Une connexion `ESTAB` entre FFmpeg et VLC doit apparaître sur le port `1234`.

Dans les journaux VLC, les lignes suivantes sont attendues :

```text
gles2 gl: Initialized libplacebo
avcodec decoder: Using DRM Video Accel for hardware decoding
```

## Personnalisation

### Changer le flux

Modifier l’URL dans `config/vlc-restream.service`, réinstaller ce fichier, puis :

```bash
sudo systemctl daemon-reload
sudo systemctl restart vlc-restream.service
sudo systemctl restart lightdm.service
```

### Désactiver l’autologin

Supprimer ou commenter dans `/etc/lightdm/lightdm.conf.d/50-vlc-kiosk.conf` :

```ini
autologin-user=pi
autologin-user-timeout=0
autologin-session=vlc-kiosk
```

L’écran de connexion restera alors affiché. La session `VLC Kiosk` pourra être choisie manuellement.

### Utiliser un autre utilisateur

Adapter simultanément :

- `User` et `Group` dans `vlc-restream.service` ;
- `autologin-user` dans `50-vlc-kiosk.conf` ;
- les chemins propres à l’utilisateur dans la documentation et les commandes de diagnostic.
