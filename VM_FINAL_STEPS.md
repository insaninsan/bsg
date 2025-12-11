# 🚀 Ubuntu VM'de Son Adımlar

## ✅ Adım 1: Projeyi Kontrol Et

Ubuntu VM terminal'inde:

```bash
cd ~/bsg
ls -la
# requirements.txt, tests/, src/ klasörlerini görmelisiniz
```

## 🔧 Adım 2: Sistem Paketlerini Kur

```bash
# Sistem güncellemesi
sudo apt-get update

# Gerekli paketler
sudo apt-get install -y python3 python3-pip python3-venv can-utils iproute2
```

## 📡 Adım 3: CAN Bus Kurulumu

```bash
# CAN modüllerini yükle
sudo modprobe can
sudo modprobe can_raw
sudo modprobe vcan

# vcan0 oluştur
sudo ip link add dev vcan0 type vcan 2>/dev/null || true
sudo ip link set up vcan0

# Kontrol et
ip link show vcan0
# Çıktı: vcan0: <NOARP,UP,LOWER_UP> ... state UNKNOWN
```

## 📦 Adım 4: Proje Bağımlılıklarını Kur

```bash
# Proje dizininde olduğunuzdan emin olun
cd ~/bsg

# Virtual environment oluştur
python3 -m venv venv

# Activate et
source venv/bin/activate

# Bağımlılıkları yükle
pip install --upgrade pip
pip install -r requirements.txt
```

## ✅ Adım 5: CAN Bus'ı Test Et (Opsiyonel)

```bash
# Terminal 1: CAN trafiğini dinle
candump vcan0

# Yeni bir terminal açın (Terminal 2)
# Test mesajı gönder
cansend vcan0 200#1234ABCDEF

# Terminal 1'de mesajı görmelisiniz!
```

## 🚀 Adım 6: CLAC-SCO Senaryosunu Çalıştır

```bash
# Virtual environment aktif olduğundan emin ol
cd ~/bsg
source venv/bin/activate

# Senaryoyu çalıştır
python3 tests/scenario_clac_sco.py
```

## 🎯 Beklenen Çıktı

Başarılı çalıştırmada şunları görmelisiniz:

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


