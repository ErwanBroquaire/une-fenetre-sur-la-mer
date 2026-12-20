# Dépannage

## 1. Collecter les informations utiles

```bash
systemctl get-default
systemctl status lightdm.service vlc-restream.service --no-pager
journalctl -b -u lightdm.service -u vlc-restream.service --no-pager | tail -n 100
tail -n 100 /home/pi/.xsession-errors
nmcli device status
free -h
top
vcgencmd measure_temp
vcgencmd get_throttled
```

`throttled=0x0` signifie qu’aucune limitation thermique n’est active.

## 2. Aucun environnement graphique au démarrage

Vérifier que le démarrage graphique et LightDM sont activés :

```bash
systemctl get-default
systemctl is-enabled lightdm.service
sudo systemctl set-default graphical.target
sudo systemctl enable lightdm.service
sudo systemctl restart lightdm.service
```

Vérifier la présence de la session :

```bash
ls -l /usr/share/xsessions/vlc-kiosk.desktop
ls -l /usr/lib/xorg/modules/drivers/modesetting_drv.so
```

Consulter les erreurs :

```bash
journalctl -b -u lightdm.service --no-pager | tail -n 100
sudo ls -la /var/log/lightdm
```

## 3. LightDM démarre, mais VLC ne s’affiche pas

Vérifier les fichiers et la syntaxe :

```bash
ls -l /usr/local/bin/vlc-kiosk-session
sh -n /usr/local/bin/vlc-kiosk-session
cat /etc/lightdm/lightdm.conf.d/50-vlc-kiosk.conf
tail -n 100 /home/pi/.xsession-errors
```

Réinstaller les fichiers depuis le projet si nécessaire, puis :

```bash
sudo systemctl restart lightdm.service
```

## 4. VLC est affiché, mais aucun flux ne arrive

### Vérifier le service FFmpeg

```bash
systemctl status vlc-restream.service --no-pager
journalctl -b -u vlc-restream.service --no-pager | tail -n 100
ss -ltnp | grep ':1234'
ss -tnp | grep ':1234'
```

Relancer la chaîne :

```bash
sudo systemctl restart vlc-restream.service
sudo systemctl restart lightdm.service
```

Le script VLC attend le port `1234` pendant 120 secondes. Si le service redémarre en boucle, consulter son journal et vérifier l’accès Internet.

### Vérifier le réseau

```bash
nmcli radio wifi
nmcli device status
ping -I wlan0 -c 2 192.168.1.1
ping -I wlan0 -c 2 1.1.1.1
```

Adapter l’adresse de la box si elle n’est pas `192.168.1.1`.

## 5. Image figée alors que VLC indique « Playing »

C’est le symptôme rencontré avec la lecture HLS/fMP4 directe : la position avançait, mais les pixels restaient identiques et `buffer deadlock prevented` apparaissait dans les journaux.

### Vérifications rapides

```bash
tail -n 100 /home/pi/.xsession-errors
ss -tnp | grep ':1234'
grep -E 'vout|avcodec' /usr/local/bin/vlc-kiosk-session
```

Configuration attendue :

```text
--vout=gles2
--avcodec-hw=drm_avcodec
'tcp://127.0.0.1:1234'
```

Ne pas supprimer le service FFmpeg sans remplacer cette entrée locale par une autre source fonctionnelle.

### Redémarrer la chaîne

```bash
sudo systemctl restart vlc-restream.service
sudo systemctl restart lightdm.service
```

### Contrôler VLC par D-Bus

```bash
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus

dbus-send --session --print-reply \
  --dest=org.mpris.MediaPlayer2.vlc \
  /org/mpris/MediaPlayer2 \
  org.freedesktop.DBus.Properties.Get \
  string:'org.mpris.MediaPlayer2.Player' string:'PlaybackStatus'
```

Résultat attendu : `string "Playing"`.

Pour le plein écran :

```bash
export DISPLAY=:0 XAUTHORITY=/home/pi/.Xauthority
window=$(xprop -root _NET_ACTIVE_WINDOW | awk '{print $NF}')
xprop -id "$window" WM_NAME _NET_WM_STATE
```

La ligne `_NET_WM_STATE(ATOM) = _NET_WM_STATE_FULLSCREEN` est attendue.

## 6. CPU très élevé

Mesurer :

```bash
top
ps -C vlc -o pid,stat,pcpu,pmem,rss,etime,time,args
vmstat 1 3
```

Si VLC approche de 100 % d’un cœur en permanence, vérifier que le décodage logiciel n’a pas été forcé :

```bash
grep -E 'vout|avcodec' /usr/local/bin/vlc-kiosk-session
```

Éviter notamment :

```text
--avcodec-hw=none
```

La configuration de référence utilise `drm_avcodec`. Après correction, redémarrer LightDM :

```bash
sudo systemctl restart lightdm.service
```

Le message `Failed to get xlease` peut apparaître si VLC DRM est lancé directement depuis SSH sans session graphique active. Utiliser la session LightDM plutôt que ce mode de test.

## 7. Pression mémoire ou swap important

```bash
free -h
vmstat 1 3
ps -C vlc -o pid,pcpu,pmem,rss,args
```

Le Raspberry Pi 3 de référence ne possède qu’environ 908 Mio de RAM. Fermer les applications inutiles. Un redémarrage peut libérer le swap, mais il ne corrigera pas à lui seul une erreur de sortie vidéo.

## 8. Wi-Fi absent après redémarrage

```bash
nmcli radio wifi
nmcli device status
nmcli -f connection.id,connection.autoconnect,connection.autoconnect-priority \
  connection show 'SFR_6708'
systemctl is-enabled NetworkManager.service
```

Réactiver et tester :

```bash
sudo nmcli radio wifi on
sudo nmcli connection up 'SFR_6708'
```

Si le profil est absent, reprendre l’étape Wi-Fi du guide d’installation. Pour un profil installé manuellement :

```bash
sudo chmod 600 /etc/NetworkManager/system-connections/SFR_6708.nmconnection
sudo nmcli connection load /etc/NetworkManager/system-connections/SFR_6708.nmconnection
```

## 9. Vérifier que la source vidéo change

FFmpeg permet de tester la source indépendamment de VLC :

```bash
URL_HLS='https://skaping2.quanteec.com/contents/encodings/live/2cd2aabc-4e85-4b27-746c-7561-6665-64-8a25-bfb5272eeeddd/media_0.m3u8'

ffmpeg -hide_banner -loglevel warning -live_start_index -1 \
  -i "$URL_HLS" -map 0:v:0 -an -frames:v 1 -update 1 -y /tmp/source-1.png
sleep 10
ffmpeg -hide_banner -loglevel warning -live_start_index -1 \
  -i "$URL_HLS" -map 0:v:0 -an -frames:v 1 -update 1 -y /tmp/source-2.png
sha256sum /tmp/source-1.png /tmp/source-2.png
```

Des empreintes différentes indiquent que la source produit de nouvelles images. Si elles sont identiques, répéter le test à plusieurs reprises avant de conclure que la source est figée.

## 10. Messages généralement sans gravité

- `PulseAudio server connection failure` : pas de serveur audio ; sans effet sur une vidéo muette.
- `Unable to find a valid menu file` pour Openbox : menu non nécessaire en mode kiosk.
- `Fragment sequence discontinuity detected` au démarrage : à surveiller seulement si la lecture ne démarre pas ou se fige.
- `deprecated pixel format used` avec FFmpeg : avertissement de conversion colorimétrique, pas nécessairement un blocage.

## 11. Restaurer la configuration de référence

```bash
cd /home/pi/une-fenetre-sur-la-mer

sudo install -m 755 config/vlc-kiosk-session /usr/local/bin/vlc-kiosk-session
sudo install -m 644 config/vlc-kiosk.desktop /usr/share/xsessions/vlc-kiosk.desktop
sudo install -m 644 config/50-vlc-kiosk.conf /etc/lightdm/lightdm.conf.d/50-vlc-kiosk.conf
sudo install -m 644 config/vlc-restream.service /etc/systemd/system/vlc-restream.service

sudo systemctl daemon-reload
sudo systemctl restart vlc-restream.service
sudo systemctl restart lightdm.service
```

## 12. Revenir temporairement au mode texte

Cette opération coupe l’affichage graphique et nécessite un redémarrage :

```bash
sudo systemctl disable --now lightdm.service vlc-restream.service
sudo systemctl set-default multi-user.target
sudo rm -f /etc/lightdm/lightdm.conf.d/50-vlc-kiosk.conf
sudo systemctl reboot
```

La configuration Wi-Fi n’est pas modifiée par cette opération.
