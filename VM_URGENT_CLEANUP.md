# 🚨 Acil Disk Temizliği - Ubuntu VM

## 1️⃣ Hemen Temizlik Yap

Ubuntu VM terminal'inde:

```bash
# APT cache temizle (çok yer kazanır)
sudo apt-get clean
sudo apt-get autoremove -y

# Eski log dosyalarını temizle
sudo journalctl --vacuum-time=1d

# Trash temizle
rm -rf ~/.local/share/Trash/*

# Snap paketlerini temizle (eğer varsa)
sudo snap list --all | awk '/disabled/{print $1, $3}' | while read snapname revision; do sudo snap remove "$snapname" --revision="$revision"; done

# bsg klasöründeki venv'i kaldır (çok yer kaplar!)
cd ~/bsg
rm -rf venv
rm -rf __pycache__
find . -name "*.pyc" -delete
find . -name "*.pyo" -delete

# Disk kullanımını tekrar kontrol et
df -h
```

## 2️⃣ macOS'tan Sadece Gerekli Dosyaları Kopyala

macOS terminal'inde:

```bash
cd /Users/earth/Downloads/bsg

# Gereksiz dosyaları hariç tutarak tar oluştur
tar czf bsg-clean.tar.gz \
    --exclude='venv' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    --exclude='.git' \
    --exclude='*.log' \
    --exclude='.pytest_cache' \
    --exclude='*.egg-info' \
    bsg

# Kopyala
scp bsg-clean.tar.gz earth@192.168.64.4:/home/earth/
```

Ubuntu VM'de:

```bash
# Eski bsg klasörünü kaldır
rm -rf ~/bsg

# Yeni temiz versiyonu aç
cd ~
tar xzf bsg-clean.tar.gz
cd bsg
ls -la
```

## 3️⃣ VM Disk Boyutunu Artır (Uzun Vadeli Çözüm)

UTM'de:
1. VM'i kapat
2. VM ayarlarına git → "Edit"
3. "Drives" sekmesine git
4. Disk boyutunu artır (11GB → 20GB veya daha fazla)
5. VM'i başlat
6. Ubuntu'da disk genişletme yap (gparted veya komut satırı)


