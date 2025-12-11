# 🚀 Ubuntu VM'de Kurulum - Son Adımlar

## ✅ Adım 1: Projeyi Kontrol Et

```bash
cd ~/bsg
ls -la
# requirements.txt, tests/, src/ klasörlerini görmelisiniz
```

## 🔧 Adım 2: Sistem Paketlerini Kur

```bash
sudo apt-get update
sudo apt-get install -y python3 python3-pip python3-venv can-utils iproute2
```

## 📡 Adım 3: CAN Bus Kurulumu

```bash
# CAN modüllerini yükle
sudo modprobe can can_raw vcan

# vcan0 oluştur
sudo ip link add dev vcan0 type vcan 2>/dev/null || true
sudo ip link set up vcan0

# Kontrol et
ip link show vcan0
# Çıktı: vcan0: <NOARP,UP,LOWER_UP> ... state UNKNOWN
```

## 📦 Adım 4: Proje Bağımlılıklarını Kur

```bash
cd ~/bsg

# Virtual environment oluştur
python3 -m venv venv

# Activate et
source venv/bin/activate

# Bağımlılıkları yükle
pip install --upgrade pip
pip install -r requirements.txt
```

## 🚀 Adım 5: CLAC-SCO Senaryosunu Çalıştır

```bash
# Virtual environment aktif olduğundan emin ol
cd ~/bsg
source venv/bin/activate

# Senaryoyu çalıştır
python3 tests/scenario_clac_sco.py
```

## 🎯 Beklenen Çıktı

```
================================================================================
CLAC-SCO: COORDINATED LOAD ALTERATION ATTACK
================================================================================
🔌 5 Charge Point başlatılıyor...
✅ 5 Charge Point bağlandı
📊 Normal akış başlatılıyor (baseline)...
✅ Baseline oluşturuldu
🚨 SALDIRI BAŞLATILIYOR: CLAC-SCO Coordinated Attack
⚠️  5/5 CP'ye saldırı komutu gönderildi
🔍 Anomali tespiti yapılıyor...
✅ CLAC-SCO saldırı senaryosu başarıyla tamamlandı!
```

---

**Hazırlayan**: Auto (Cursor AI)
**Tarih**: 2025-01-27


