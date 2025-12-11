# 🔧 UTM Shared Folder Düzeltme

## Ubuntu VM'de (Terminal):

```bash
# 1. SPICE guest tools kur (shared folder için gerekli)
sudo apt-get update
sudo apt-get install -y spice-vdagent spice-webdavd

# 2. VM'i yeniden başlat
sudo reboot
```

## Yeniden Başladıktan Sonra:

```bash
# 1. Shared folder'ı kontrol et
ls -la /media/
ls -la /run/user/$(id -u)/gvfs/

# 2. Tüm mount edilmiş dosya sistemlerini kontrol et
mount | grep -i spice
mount | grep -i 9p
df -h

# 3. Manuel mount denemesi (eğer otomatik mount edilmediyse)
sudo mkdir -p /mnt/bsg
# UTM genellikle /dev/sda1 veya benzeri kullanır
# mount komutunu UTM'den öğrenmek gerekir
```

## Alternatif: SSH Kurulumu (Daha Güvenilir)

```bash
# Ubuntu VM'de
sudo apt-get update
sudo apt-get install -y openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh

# Firewall kontrolü
sudo ufw allow ssh
sudo ufw status

# IP adresini öğren
hostname -I
```

## En Kolay: Git Clone (Eğer Repo Varsa)

Eğer projeniz GitHub'da veya başka bir git repo'sunda ise:

```bash
# Ubuntu VM'de
sudo apt-get install -y git
git clone <repo-url> ~/bsg
cd ~/bsg
```


