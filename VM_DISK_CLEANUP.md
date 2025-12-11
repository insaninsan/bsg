# 🧹 Ubuntu VM Disk Temizliği

## 1️⃣ Disk Alanını Kontrol Et

Ubuntu VM terminal'inde:

```bash
# Disk kullanımını kontrol et
df -h

# Home dizinindeki büyük dosyaları bul
du -sh ~/* | sort -h
```

## 2️⃣ Gereksiz Dosyaları Temizle

```bash
# APT cache temizle
sudo apt-get clean
sudo apt-get autoremove

# Snap paketlerini temizle (eğer kullanıyorsanız)
sudo snap list
# Gereksiz snap'leri kaldır

# Eski log dosyalarını temizle
sudo journalctl --vacuum-time=3d

# Trash temizle
rm -rf ~/.local/share/Trash/*
```

## 3️⃣ bsg Klasöründeki Gereksiz Dosyaları Kaldır

```bash
cd ~/bsg

# venv klasörünü kaldır (VM'de yeniden oluşturacağız)
rm -rf venv

# __pycache__ klasörlerini temizle
find . -type d -name __pycache__ -exec rm -r {} + 2>/dev/null || true

# .pyc dosyalarını temizle
find . -name "*.pyc" -delete

# .git klasörünü kaldır (eğer varsa ve gereksizse)
# rm -rf .git
```

## 4️⃣ macOS'tan Sadece Gerekli Dosyaları Kopyala

macOS terminal'inde:

```bash
# bsg klasörüne git
cd /Users/earth/Downloads/bsg

# Gereksiz dosyaları hariç tutarak tar oluştur
tar czf bsg-clean.tar.gz \
    --exclude='venv' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='.git' \
    --exclude='*.log' \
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

## 5️⃣ VM Disk Boyutunu Artır (Gerekirse)

UTM'de:
1. VM'i kapat
2. VM ayarlarına git
3. "Drives" sekmesine git
4. Disk boyutunu artır (örn: 20GB → 30GB)

---

## 💡 Alternatif: Minimal Kurulum

Sadece gerekli dosyaları kopyala:

```bash
# macOS'tan sadece kaynak kodları kopyala
cd /Users/earth/Downloads/bsg
scp -r src/ tests/ requirements.txt config/ earth@192.168.64.4:/home/earth/bsg-minimal/
```

Ubuntu VM'de:

```bash
cd ~/bsg-minimal
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 tests/scenario_clac_sco.py
```


