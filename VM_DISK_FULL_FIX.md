# 🚨 Disk Dolu - Acil Çözüm

## 1️⃣ Hemen Temizlik Yap

Ubuntu VM terminal'inde:

```bash
# APT cache temizle
sudo apt-get clean
sudo apt-get autoremove -y

# Eski log dosyalarını temizle
sudo journalctl --vacuum-time=1d

# pip cache temizle (çok yer kazanır!)
pip cache purge

# Trash temizle
rm -rf ~/.local/share/Trash/*

# Disk kullanımını kontrol et
df -h
```

## 2️⃣ Minimal Kurulum (Sadece Gerekli Paketler)

Eğer hala yer yoksa, sadece gerekli paketleri yükleyelim:

```bash
cd ~/bsg
source venv/bin/activate

# Sadece temel paketleri yükle
pip install ocpp==0.22.0 websockets==12.0 python-can==4.3.1 cantools==39.4.1

# Test için gerekli minimum paketler
pip install pytest==7.4.3 pytest-asyncio==0.21.1
```

## 3️⃣ Alternatif: VM Disk Boyutunu Artır

UTM'de:
1. VM'i kapat
2. VM ayarlarına git → "Edit"
3. "Drives" sekmesine git
4. Disk boyutunu artır (11GB → 20GB)
5. VM'i başlat
6. Ubuntu'da disk genişletme yap

---

## 💡 En İyi Çözüm: VM Disk Boyutunu Artır

11GB çok küçük. En az 20GB önerilir.


