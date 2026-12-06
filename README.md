# CachyOS-BBR3-ve-bpftune-optimizasyonu

CachyOS üzerinde Google BBRv3 ve bpftune-gaming ikilisini birleştirerek ağ tıkanıklığını (bufferbloat) önleyebilir, indirme hızlarını maksimize edebilir ve çevrimiçi oyunlarda düşük gecikmeli, dalgalanmasız (jitter-free) bir bağlantı elde edebilirsiniz.
Bu rehber, konuşmamız boyunca uyguladığımız ve doğruladığımız adımların tamamını, teknik açıklamaları ve geri alma yöntemleriyle birlikte tek bir kaynakta toplar.

1. Yapılan Değişiklikler Ne Anlama Geliyor?

Bu kurulumda ağ katmanının iki farklı yönünü birbirini tamamlayacak şekilde yapılandırıyoruz:
• Google BBRv3 (tcp_bbr3): Standart Linux çekirdeklerinde kullanılan cubic algoritması, paket kaybı yaşanana kadar veri gönderim hızını artırır ve kayıp olduğunda hızı aniden keser; bu da ağ tampon belleklerinin şişmesine (bufferbloat) ve ping sıçramalarına yol açar. BBRv3, ağ hattının gerçek bant genişliğini ve gidiş-dönüş süresini (RTT) sürekli ölçerek tamponları şişirmeden maksimum hızda veri iletir. Özellikle arka planda indirme/yükleme varken bağlantının boğulmasını önler.
• Fair Queue (fq): BBRv3 algoritmasının en verimli şekilde çalışması için gereken paket zamanlayıcısıdır. Veri paketlerini akışlara göre adil biçimde sıraya dizerek gecikme süresini minimumda tutar.
• bpftune-gaming: eBPF teknolojisini kullanarak Linux çekirdeğinin ağ parametrelerini anlık trafiğe göre gerçek zamanlı ayarlayan hafif bir servistir. BBRv3 yalnızca TCP trafiğini yönetirken, bpftune-gaming çevrimiçi oyunların kullandığı yoğun UDP paket akışını algıladığı anda devreye girer; ağ kartı sorgulama sürelerini (netdev_budget) ve UDP tampon belleklerini (rmem/wmem) düşük gecikme (gaming) profiline çeker, oyun kapandığında ise ayarları normale döndürür.

2. Adım Adım Kurulum ve Yapılandırma Rehberi


Adım 1: bpftune-gaming Paketinin Kurulumu ve Etkinleştirilmesi

CachyOS depolarındaki oyun yamalı sürümü kurun ve servisi sistem her açıldığında otomatik başlayacak şekilde ayarlayın:
bash
sudo pacman -S bpftune-gaming
sudo systemctl enable --now bpftune
Kodu dikkatli kullanın.

Adım 2: Çekirdekte BBRv3 Desteğini Doğrulama

Kullandığınız CachyOS çekirdeğinde (linux-cachyos veya linux-cachyos-rc) BBRv3 modülünün mevcut olduğunu kontrol edin:
bash
zgrep -i bbr /proc/config.gz
Kodu dikkatli kullanın.
(Çıktıda CONFIG_TCP_CONG_BBR3=m veya =y satırını görmelisiniz.)

Adım 3: BBRv3 Modülünü Açılışta Otomatik Yüklenecek Şekilde Ayarlama

CachyOS çekirdeklerinde standart bbr (v1) ile bbr3 ayrı modüller olarak gelir. Sistem açılışında tcp_bbr3 modülünün otomatik yüklenmesi için yapılandırma dosyasını oluşturun:
bash
echo "tcp_bbr3" | sudo tee /etc/modules-load.d/bbr3.conf
Kodu dikkatli kullanın.

Adım 4: BBRv3 ve fq Paket Zamanlayıcısını Kalıcı Hale Getirme

Çekirdeğin varsayılan tıkanıklık kontrol algoritmasını bbr3 ve kuyruk yöneticisini fq olarak tanımlayın:
bash
printf "net.core.default_qdisc = fq\nnet.ipv4.tcp_congestion_control = bbr3\n" | sudo tee /etc/sysctl.d/99-bbr3.conf
Kodu dikkatli kullanın.

Adım 5: Çakışmayı Önleyerek Ayarları Hemen Aktif Etme

bpftune servisi arka planda eski tcp_bbr modülünü bellekte tutuyor olabileceği için servisi geçici olarak durdurun, eski modülü çıkarıp tcp_bbr3'ü yükleyin ve servisi tekrar başlatın:
bash
sudo systemctl stop bpftune
sudo modprobe -r tcp_bbr 2>/dev/null
sudo modprobe tcp_bbr3 && sudo sysctl --system
sudo systemctl start bpftune
Kodu dikkatli kullanın.

3. Doğrulama ve Logların Yorumlanması

Kurulumun kusursuz çalıştığını şu iki komutla kontrol edebilirsiniz:
1. Aktif Algoritma ve Zamanlayıcı Kontrolü:
bash
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
Kodu dikkatli kullanın.
Beklenen Çıktı:
text
net.ipv4.tcp_congestion_control = bbr3
net.core.default_qdisc = fq
Kodu dikkatli kullanın.
2. bpftune Servis Durumu Kontrolü:
bash
systemctl status bpftune
Kodu dikkatli kullanın.
• Gaming tuner ready: Oyun trafiği izleyicisinin aktif olduğunu gösterir.
• Applied CASUAL / GAMING profile: Bir oyun açtığınızda UDP paketlerinin algılandığını ve düşük gecikme ayarlarının uygulandığını gösterir.
• Invalid argument Uyarıları (Zararsız): Servis ilk başladığında görünen neigh_table_tuner.so veya sysctl_tuner.so uyarıları, güncel çekirdek sürümlerindeki isim değişikliklerinden kaynaklanan zararsız bildirimlerdir; oyun ve tampon bellek modüllerinin çalışmasını engellemez. Ayrıca bbr3 kilitli olduğu için bpftune'un eski tcp_bbr modülünü yükleyemeyip pas geçmesi de beklenen ve sağlıklı bir durumdur.

4. Tüm Değişiklikleri Geri Alma (Varsayılana Dönme)

İleride tüm bu ayarları kaldırıp CachyOS'in orijinal ağ yapılandırmasına dönmek isterseniz şu komutları sırasıyla çalıştırmanız yeterlidir:
bash
sudo rm -f /etc/modules-load.d/bbr3.conf /etc/sysctl.d/99-bbr3.conf
sudo systemctl disable --now bpftune
sudo sysctl -w net.core.default_qdisc=fq_codel net.ipv4.tcp_congestion_control=cubic
sudo sysctl --system
Kodu dikkatli kullanın.
Bu rehberi ileride kullanmak üzere Markdown (.md) dosyası olarak bilgisayarınıza indirmek ister misiniz, yoksa başka bir bölüm eklememi ister misiniz?
