# 🔄 SCP ile Tekrar Kopyalama

## Ubuntu VM'de Kontrol

```bash
# Home dizininde bsg var mı kontrol et
ls -la ~/
ls -la ~/bsg 2>/dev/null || echo "bsg klasörü bulunamadı"
```

## macOS'tan Tekrar Kopyalama

macOS terminal'inde (proje dizininde):

```bash
# Önce IP adresini kontrol et (Ubuntu VM'de hostname -I)
# Sonra SCP ile kopyala
scp -r /Users/earth/Downloads/bsg earth@192.168.64.4:/home/earth/

# Şifre soracak (Ubuntu şifreniz)
# Kopyalama sırasında ilerlemeyi göreceksiniz
```

## Alternatif: Sadece Gerekli Dosyaları Kopyala

Eğer tüm klasör çok büyükse, sadece gerekli dosyaları kopyalayabiliriz:

```bash
# macOS'tan
cd /Users/earth/Downloads
tar czf bsg.tar.gz bsg
scp bsg.tar.gz earth@192.168.64.4:/home/earth/

# Ubuntu VM'de
cd ~
tar xzf bsg.tar.gz
cd bsg
ls -la
```


