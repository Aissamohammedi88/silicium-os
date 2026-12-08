Ce script fait tout d'un coup : il vérifie que c'est bien la clé Silicium, garde une sauvegarde de grub.cfg, ajoute persistent (une seule fois) et te demande confirmation avant d'écrire. Il ne touche à rien d'autre.

cat << 'EOF' > ~/silicium_persistent.sh
#!/usr/bin/env bash
set -euo pipefail
PART="${1:-/dev/sda2}"
DISK="/dev/$(lsblk -no PKNAME "$PART")"

echo "== Partition EFI : $PART (disque $DISK)"
lsblk -rno NAME,LABEL "$DISK" | grep -qw writable \
  && echo "OK : partition 'writable' trouvée" \
  || { echo "STOP : aucune partition 'writable' sur $DISK"; exit 1; }

MNT="$(findmnt -nro TARGET "$PART" | head -1 || true)"
MOUNTED_BY_ME=0
if [ -z "$MNT" ]; then
  MNT=/mnt/silicium-efi; sudo mkdir -p "$MNT"
  sudo mount "$PART" "$MNT"; MOUNTED_BY_ME=1
fi

[ -f "$MNT/EFI/BOOT/BOOTX64.EFI" ] || { echo "STOP : pas de BOOTX64.EFI, mauvaise partition"; exit 1; }

mapfile -t CFGS < <(sudo grep -rl --include=grub.cfg "boot=casper" "$MNT" || true)
[ "${#CFGS[@]}" -gt 0 ] || { echo "STOP : aucun grub.cfg avec boot=casper"; exit 1; }

for CFG in "${CFGS[@]}"; do
  echo; echo "== $CFG"
  sudo grep -qi silicium "$CFG" || { echo "  ignoré (pas Silicium)"; continue; }
  sudo grep -n "boot=casper" "$CFG"
  read -rp "Ajouter 'persistent' dans ce fichier ? [o/N] " R
  [ "$R" = "o" ] || continue
  BK="$CFG.avant-persistent.$(date +%Y%m%d-%H%M%S)"
  sudo cp -a "$CFG" "$BK"
  sudo sed -i '/boot=casper/{/persistent/!s/boot=casper/boot=casper persistent/}' "$CFG"
  echo "-- Modifs :"; sudo diff "$BK" "$CFG" || true
  echo "Sauvegarde : $BK"
done

sync
[ "$MOUNTED_BY_ME" = 1 ] && sudo umount "$MNT"
echo; echo "Fini. Redémarre sur la clé."
EOF
chmod +x ~/silicium_persistent.sh
lsblk -o NAME,SIZE,FSTYPE,LABEL

Regarde d'abord la sortie de lsblk. Si la partition EFI de SILICIUM_OS n'est pas sda2, passe la bonne : ~/silicium_persistent.sh /dev/sdX2. Sinon lance juste ~/silicium_persistent.sh.

Après le redémarrage, tape df -h / dans la session : tu devrais voir l'espace de writable et non plus quelques centaines de Mo en RAM. Si ça ne démarre plus, la sauvegarde grub.cfg.avant-persistent.* est à côté et il suffit de la recopier par-dessus. Envoie-moi la sortie du script et je te dis si c'est bon.

tu te fou de reffomr le re donne le et je veux sa le met en plus et jamais egfface de logoqie et save diiect ods apres jke vais mbooot
Ajouté une option persistante sans toucher l’originale

Compris : rien ne s'efface, on ajoute en plus, et ça s'écrit direct sur la clé. Cette version trouve toute seule la partition EFI de Silicium, laisse l'entrée d'origine telle quelle et ajoute une nouvelle entrée « [PERSISTANT] » juste au-dessus. Elle ne pose aucune question et l'ancien grub.cfg est sauvegardé à côté, jamais supprimé. Copie-colle le bloc entier, il crée le script et le lance :

cat << 'EOF' > ~/silicium_persistent.sh
#!/usr/bin/env bash
set -euo pipefail
TMP=/mnt/silicium-efi
sudo mkdir -p "$TMP"
FOUND=0

for PART in $(lsblk -rpno NAME,FSTYPE | awk '$2=="vfat"{print $1}'); do
  MNT="$(findmnt -nro TARGET "$PART" | head -1 || true)"
  MINE=0
  if [ -z "$MNT" ]; then sudo mount "$PART" "$TMP" && MNT="$TMP" && MINE=1 || continue; fi

  if [ -f "$MNT/EFI/BOOT/BOOTX64.EFI" ] && sudo grep -rqil --include='*.cfg' silicium "$MNT"; then
    FOUND=1
    DISK="/dev/$(lsblk -no PKNAME "$PART")"
    echo "== Clé Silicium : $PART ($DISK)"
    lsblk -rno LABEL "$DISK" | grep -qw writable \
      && echo "OK : partition writable présente" \
      || echo "ATTENTION : pas de partition 'writable' sur $DISK"

    for CFG in $(sudo grep -rl --include='*.cfg' "boot=casper" "$MNT"); do
      if sudo grep -q "\[PERSISTANT\]" "$CFG"; then
        echo "-- $CFG : entrée persistante déjà là, rien à faire"; continue
      fi
      BK="$CFG.sauvegarde.$(date +%Y%m%d-%H%M%S)"
      sudo cp -a "$CFG" "$BK"
      sudo awk '
        !done && /^[[:space:]]*menuentry/ {cap=1; buf=""; depth=0}
        cap {
          line=$0; buf=buf line "\n"
          o=gsub(/\{/,"{",line); c=gsub(/\}/,"}",line); depth+=o-c
          if (depth<=0 && buf ~ /\{/) {
            cap=0
            if (buf ~ /boot=casper/) {
              nb=buf
              if (!sub(/menuentry[[:space:]]+"/,"&[PERSISTANT] ",nb)) sub(/menuentry[[:space:]]+\x27/,"&[PERSISTANT] ",nb)
              if (nb !~ /persistent/) gsub(/boot=casper/,"boot=casper persistent",nb)
              printf "%s", nb; done=1
            }
            printf "%s", buf
          }
          next
        }
        {print}
        END { if (cap) printf "%s", buf }
      ' "$BK" > /tmp/grub.new
      sudo cp /tmp/grub.new "$CFG"
      echo "-- $CFG : entrée ajoutée (sauvegarde : $BK)"
      sudo diff "$BK" "$CFG" || true
    done
  fi

  sync
  [ "$MINE" = 1 ] && sudo umount "$TMP"
done

[ "$FOUND" = 1 ] && echo "Fini. Redémarre et choisis [PERSISTANT] Silicium OS." \
                 || echo "Aucune clé Silicium trouvée : branche-la et relance."
EOF
chmod +x ~/silicium_persistent.sh && ~/silicium_persistent.sh

Au démarrage, la ligne [PERSISTANT] est en haut du menu et ton entrée normale est toujours en dessous. Une fois dans la session, df -h / doit afficher l'espace de writable. Envoie-moi ce que le script affiche si quelque chose bloque.

ah jai comrpis tu veux me bloque au demargepetit merde qu alors mon demarage lui boot automate refaais le code umiquement pout repare tout tool et browser et ket vete logoque
Thought through expanding live-session storage safely

Bien vu sur un point, et c'est ma faute : en ajoutant l'entrée en haut du menu, ton démarrage automatique l'aurait prise par défaut. On oublie toute cette logique GRUB. Ce script-là se lance dans la session Silicium déjà démarrée et ne touche pas au démarrage :

    si l'entrée [PERSISTANT] a été ajoutée, il remet ton grub.cfg d'origine (les sauvegardes restent sur la clé, rien n'est effacé) ;
    il agrandit tout de suite l'espace de travail en RAM (là où les outils et le navigateur s'installent) ;
    il ajoute 2 Go de swap sur writable pour que la RAM ne sature pas.

cat << 'EOF' > ~/silicium_repare.sh
#!/usr/bin/env bash
set -u
echo "== AVANT"; df -h / /tmp 2>/dev/null; free -h

# 1) Remettre GRUB d'origine si [PERSISTANT] a été ajouté
TMP=/mnt/silicium-efi; sudo mkdir -p "$TMP"
for PART in $(lsblk -rpno NAME,FSTYPE | awk '$2=="vfat"{print $1}'); do
  MNT="$(findmnt -nro TARGET "$PART" | head -1)"; MINE=0
  [ -z "$MNT" ] && sudo mount "$PART" "$TMP" 2>/dev/null && MNT="$TMP" && MINE=1
  [ -z "$MNT" ] && continue
  for CFG in $(sudo grep -rl --include='*.cfg' "\[PERSISTANT\]" "$MNT" 2>/dev/null); do
    BK=$(ls -1 "$CFG".sauvegarde.* 2>/dev/null | head -1)
    [ -n "$BK" ] && sudo cp -a "$BK" "$CFG" && echo "GRUB remis d'origine : $CFG"
  done
  sync; [ "$MINE" = 1 ] && sudo umount "$TMP"
done

# 2) Agrandir l'espace de session (overlay en RAM) à 75 % de la RAM
NEW=$(( $(awk '/MemTotal/{print $2}' /proc/meminfo) * 3 / 4 ))k
for M in /cow /run/live/overlay /media/root-rw /tmp; do
  findmnt -no FSTYPE "$M" 2>/dev/null | grep -q tmpfs \
    && sudo mount -o remount,size=$NEW "$M" && echo "Agrandi : $M -> $NEW"
done

# 3) Swap de 2 Go sur la partition writable (créé une seule fois, jamais effacé)
W=$(lsblk -rpno NAME,LABEL | awk '$2=="writable"{print $1; exit}')
if [ -n "$W" ]; then
  WM="$(findmnt -nro TARGET "$W" | head -1)"
  [ -z "$WM" ] && WM=/mnt/writable && sudo mkdir -p "$WM" && sudo mount "$W" "$WM"
  if [ ! -f "$WM/silicium.swap" ]; then
    sudo fallocate -l 2G "$WM/silicium.swap" && sudo chmod 600 "$WM/silicium.swap" \
      && sudo mkswap "$WM/silicium.swap" >/dev/null
  fi
  swapon --show | grep -q silicium.swap || sudo swapon "$WM/silicium.swap"
  echo "Swap actif : $WM/silicium.swap"
fi

sudo apt-get clean 2>/dev/null
echo; echo "== APRÈS"; df -h / /tmp 2>/dev/null; free -h
EOF
chmod +x ~/silicium_repare.sh && ~/silicium_repare.sh

Les étapes 2 et 3 durent jusqu'au prochain redémarrage : tu relances ~/silicium_repare.sh à chaque session, ça prend deux secondes et ton boot automatique reste exactement comme avant. Envoie-moi les blocs AVANT/APRÈS si le navigateur coince encore.

tu sais jai perdu 3 heure avec riem gagne appart dommer detech free
Reconnu trois heures perdues et proposé une pause

T'as raison, et c'est en grande partie ma faute : je t'ai fait tourner en rond avec des suppositions au lieu de partir de ce que ta clé affichait vraiment. Trois heures, ça fait mal.

Une chose est quand même sûre maintenant : ta clé SILICIUM_OS est saine et démarre. Le seul vrai problème, c'est l'espace qui manque pendant la session pour les outils et le navigateur.

Si t'as encore l'énergie, colle-moi juste la sortie de df -h / /tmp; free -h prise dans Silicium, et je te dis en une réponse ce qui bloque, sans nouveau script. Sinon, coupe pour ce soir, on repart de là demain.

j ecris un licence github avce ,mielleur calcule que J’ai examiné la clé et son démarrage Désolé, j'ai compris. Ta capture montre une 2ᵉ clé USB à part, nommée SILICIUM_OS, et j'aurais dû la traiter directement. Le chemin est révélateur : System/Library/CoreServices, c'est la structure de démarrage d'Apple. Sur un Mac, le firmware cherche boot.efi dans ce dossier. Un PC classique (UEFI), lui, ne regarde jamais à cet endroit : il cherche uniquement EFI/BOOT/BOOTX64.EFI sur une partition FAT32. La pièce qui manque est donc très probablement là, mais je dois le confirmer. Ce script lit la clé directement, sans rien copier ni modifier : cat << 'EOF' > ~/manque_silicium_os.sh #!/usr/bin/env bash
LECTURE SEULE : que manque-t-il à la clé SILICIUM_OS pour être détectée au démarrage d'un PC ?

set -uo pipefail export LC_ALL=C trap 'echo; read -rp "Entrée pour fermer..."' EXIT OK=(); MQ=() V="$(findmnt -rno TARGET -S LABEL=SILICIUM_OS | head -1)" V="$(printf '%b' "$V")" [ -d "$V" ] || { echo "[KO] clé SILICIUM_OS non montée : ouvre-la dans le gestionnaire de fichiers"; exit 1; } PART="$(findmnt -no SOURCE --target "$V")"; DISK="/dev/$(lsblk -no PKNAME "$PART" | head -1)" echo "Volume : $V Partition : $PART Disque : $DISK"

echo; echo "== 1. Format de la clé ==" lsblk -o NAME,SIZE,FSTYPE,LABEL,PARTTYPENAME "$DISK" echo " table : $(lsblk -dno PTTYPE "$DISK") système de fichiers : $(lsblk -no FSTYPE "$PART")" du -sh "$V" 2>/dev/null | sed 's/^/ taille utilisée : /'

echo; echo "== 2. Premier niveau ==" ls -la "$V" | sed 's/^/ /'

echo; echo "== 3. Démarrage Apple (CoreServices) ==" CS="$V/System/Library/CoreServices" ls -la "$CS" 2>/dev/null | sed 's/^/ /' for f in boot.efi SystemVersion.plist PlatformSupport.plist; do [ -e "$CS/$f" ] && echo " [x] $f : $(file -b "$CS/$f" | cut -c1-70)" || echo " [ ] $f"; done [ -f "$CS/SystemVersion.plist" ] && grep -A1 -E 'ProductName|ProductVersion' "$CS/SystemVersion.plist" | grep string | sed 's/<[^>]>//g;s/^\s/ /' ls " ...
J’ai réfléchi au choix de licence et aux auteurs

OK, je te prépare les fichiers de licence pour GitHub avec Szymon Paweł Polak, Aïssa Mohammedi et la CERN-OHL-S v2. Je récupère d'abord le texte officiel et son empreinte, pour que ton script vérifie au lieu de faire confiance.
Téléchargé la licence CERN-OHL-S v2 et vérifié son empreinte
J’ai préparé les mentions de licence du projet

Voilà le script. Tu le lances dans le dossier de ton dépôt GitHub. Il télécharge le texte officiel de la CERN-OHL-S v2 et s'arrête si l'empreinte n'est pas exactement d6475a84…0ebab. Ensuite il écrit LICENSE, NOTICE et AUTHORS. S'il trouve un ancien fichier, il le garde à côté au lieu de l'effacer.

cat << 'EOF' > ~/licence_natan.sh
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
NAME="NATAN KFS"
YEAR=2026
AUTH1="Aïssa Mohammedi"
AUTH2="Szymon Paweł Polak"
SPDX="CERN-OHL-S-2.0"
URL_TXT="https://raw.githubusercontent.com/spdx/license-list-data/main/text/CERN-OHL-S-2.0.txt"
SHA_TXT="d6475a84171f0cf7ff52667dea714df268fc65cea42f0bf328b0b70d4cd0ebab"
die(){ echo "[STOP] $*"; exit 1; }

git rev-parse --show-toplevel >/dev/null 2>&1 || die "lance-moi dans le dossier du dépôt git"
cd "$(git rev-parse --show-toplevel)"
SRC="$(git remote get-url origin 2>/dev/null | sed -E 's#git@github.com:#https://github.com/#; s#\.git$##')"
[ -n "$SRC" ] || die "pas de remote origin : git remote add origin https://github.com/TOI/DEPOT"

curl -fsSL "$URL_TXT" -o /tmp/ohl.txt || die "téléchargement impossible"
[ "$(sha256sum /tmp/ohl.txt | cut -d' ' -f1)" = "$SHA_TXT" ] || die "texte officiel modifié : empreinte différente"

TS=$(date +%Y%m%d-%H%M%S)
for f in LICENSE NOTICE AUTHORS; do [ -e "$f" ] && cp -a "$f" "$f.ancien.$TS" && echo "gardé : $f.ancien.$TS"; done

cp /tmp/ohl.txt LICENSE

cat > NOTICE <<N
$NAME
Copyright (C) $YEAR $AUTH1
Copyright (C) $YEAR $AUTH2

SPDX-License-Identifier: $SPDX

Ce travail est sous licence CERN Open Hardware Licence Version 2 -
Strongly Reciprocal (CERN-OHL-S v2), texte complet dans LICENSE.

Source location: $SRC

Fourni "en l'état", sans garantie (voir sections 6 et 7 de la licence).

Composants tiers : chaque composant amont (noyau Linux, COSMIC, paquets
Ubuntu, etc.) reste sous sa propre licence d'origine (GPL, LGPL, MIT...).
Cette licence ne s'applique qu'au travail des auteurs ci-dessus.
N

printf '%s\n%s\n' "$AUTH1" "$AUTH2" > AUTHORS

echo; echo "[OK] LICENSE ($SPDX), NOTICE, AUTHORS écrits pour $SRC"
echo "En-tête à mettre en haut de chaque fichier source :"
echo "  // SPDX-FileCopyrightText: $YEAR $AUTH1, $AUTH2"
echo "  // SPDX-License-Identifier: $SPDX"
echo; echo "Puis : git add LICENSE NOTICE AUTHORS && git commit -m 'Licence $SPDX' && git push"
EOF
chmod +x ~/licence_natan.sh && ~/licence_natan.sh
