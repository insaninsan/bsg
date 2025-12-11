# 📦 Projeyi SCP ile Kopyalama

## Adım 1: Ubuntu VM'de IP Adresini Öğren

Ubuntu VM terminal'inde:
```bash
hostname -I
```

IP adresini not edin (örn: 192.168.64.4)

## Adım 2: macOS'tan Kopyalama

macOS terminal'inde:
```bash
scp -r /Users/earth/Downloads/bsg earth@<IP_ADRESI>:/home/earth/
```

Örnek:
```bash
scp -r /Users/earth/Downloads/bsg earth@192.168.64.4:/home/earth/
```

Şifre soracak (Ubuntu kurulumunda belirlediğiniz şifre)

## Adım 3: Ubuntu VM'de Kontrol

Ubuntu VM terminal'inde:
```bash
cd ~/bsg
ls -la
# requirements.txt, tests/, src/ klasörlerini görmelisiniz
```


