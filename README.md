# MERHABA HOŞGELDİN! MİNİ PROJEM WAZUH AGENT

## AMAÇ
Debian tabanlı sunucumda Wazuh Agent entegrasyonu, tehdit simülasyonu, log triajı ve sistem temizliği süreçlerinin uygulamalı dokümantasyonumu sırasıyla anlatıyorum. 

## LAB ADIMLARI

1. **Wazuh Agent Kurulumu ve Doğrulama**
   * * GPG anahtarı ekleme ve depo yapılandırması.
   * wazuh-agent kurulumu ve servis durum kontrolü.
     
2. **Ağ Haberleşme Testi**
   * Kali Linux ve hedef sunucu arası ping ve nmap port doğrulaması
     
3. **Başarısız SSH Giriş Denemeleri ve Log Analizi**
   * Kali'den hatalı parola denemeleri.
   * /var/log/auth.log üzerinden inceleme.
     
4. **Zamanlanmış Görev Kontrolü**
   * crontab ve cron dizinlerinin persistence amacıyla inceleme
    
5. **Sistem Temizliği ve Fabrika Ayarlarına Dönüş**

------------------------------------------------------------------
Evet başlıyoruz

### GPG Anahtarını ekledim.
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /usr/share/keyrings/wazuh.gpg

### Okuma izinlerini değiştirdim.
sudo chmod 644 /usr/share/keyrings/wazuh.gpg

### Wazuh paketlerini indirdim.
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

### Paket listesini güncelledim.
sudo apt update

### Bağlanıyorum.
sudo WAZUH_MANAGER="<xxx.xxx.x.xxx>" sudo apt install wazuh-agent -y

### Servisleri başlatıyorum.
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent


### Kali'den Ubuntu server'a ping atıyorum.
ping ubuntu server ip

### TCP portu kontrol.
nc -zv <xxx.xxx.x.xxx> 1514

### Başarısız giriş denemesi yapıyorum.
ssh invaliduser@<xxx.xxx.x.xxx>

### Başarsız giriş denemeleri yaptıktan sonra oluşturduğu logu izliyorum.
sudo grep -i "failed" /var/log/auth.log | tail -n 10

### Persistence Kontrolü
sudo crontab -e

### En alt satıra her dakika root yetkisiyle arkada çalışacak persistence senaryosu.
"* * * * *" /bin/bash -c 'echo "Suspicious persistence test" >> /tmp/persistence_test.log'

### Çalışıp çalışmadığını kontrol ediyorum Syslog.
sudo grep -i "CRON" /var/log/syslog | tail -n 5

### Sistem temizliği fabrika ayarlarına dönüş.
sudo rm -f /tmp/persistence_test.log
sudo crontab -r

sudo apt purge wazuh-agent -y
sudo rm -rf /var/ossec /etc/apt/sources.list.d/wazuh.list /usr/share/keyrings/wazuh.gpg
sudo apt autoremove -y

Lab sırasında oluşan geçici dosyaları sildim ve root crontab tablosunu sildikten sonra Wazuh Agent programını ve tüm artık conf. dosyalarını kalıcı olarak siliyorum.


# TEŞEKKÜRLER 
# SİBER GÜVENLİK ANALİSTİ MUSTAFA NERGİS




