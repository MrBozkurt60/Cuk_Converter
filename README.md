# CUK TİPİ DC/DC DÖNÜŞTÜRÜCÜ TASARIMI VE ANALİZİ

Bu projede, MATLAB/Simulink ortamında bir Cuk dönüştürücü (Cuk Converter) devresinin tasarımı, simülasyonu ve analizi gerçekleştirilmiştir. Standart ölçüm araçlarının ötesine geçilerek, devrenin kritik noktalarındaki akım ve gerilim dalgalanmalarını (maksimum ve minimum değerlerini , bunların farkı olan delta değerini) gerçek zamanlı olarak ölçmek için özel MATLAB fonksiyonları (algoritmalar) geliştirilmiştir.

<img width="1748" height="678" alt="Ekran görüntüsü 2026-12-29 091829" src="https://github.com/user-attachments/assets/223d80b7-d7d4-45cc-a886-511853980c15" />

Devre; giriş DC kaynağı, anahtarlama elemanı (IGBT), diyot, enerji depolama elemanları (iki adet bobin: $L_1$, $L_2$ ve iki adet kondansatör: $C_1$, $C_2$) ve rezistif bir yükten oluşmaktadır. Cuk dönüştürücünün doğası gereği hem giriş hem de çıkış akımları sürekli (continuous) formdadır.

Devre Parametreleri
E=12;
D=0.25;
Iyuk=1.25;
L1=180e-6;
L2=150e-6;
C1=200e-6;
C2=220e-6;
f=25e3;
Vyuk=E*D/(1-D);
R=Vyuk/Iyuk;

Giriş Akımı Ortalama Değeri: 0.418A
Giriş Bobini ($L_1$) Akım Dalgalanması ($\Delta I_{L1}$):$0.6446\text{ A}$ (Max: $0.7345\text{ A}$ | Min: $0.0898\text{ A}$)
Çıkış Bobini ($L_2$) Akım Dalgalanması ($\Delta I_{L2}$):$0.7738\text{ A}$ (Max: $1.63\text{ A}$ | Min: $0.856\text{ A}$)

<img width="1283" height="541" alt="Ekran görüntüsü 2026-12-29 092521" src="https://github.com/user-attachments/assets/d5b4fa59-7dcb-43cc-b9b7-d8ce2d7de038" />

Anahtar (IGBT) Maksimum Akımı: $2.364\text{ A}$
Aktarım Kondansatörü ($C_1$) Gerilim Dalgalanması ($\Delta V_{C1}$):$0.061\text{ V}$ (Max: $16.02\text{ V}$ | Min: $15.96\text{ V}$)

<img width="1360" height="517" alt="Ekran görüntüsü 2026-12-29 092511" src="https://github.com/user-attachments/assets/5c506377-5af2-4f4c-a4aa-c53536cd9401" />

Yük Gerilimi Ortalama Değeri: 3.999V
Çıkış Kondansatörü ($C_2$) Gerilim Dalgalanması ($\Delta V_{C2}$):$0.018\text{ V}$ (Max: $4.006\text{ V}$ | Min: $3.988\text{ V}$)

<img width="1387" height="621" alt="Ekran görüntüsü 2026-12-29 092530" src="https://github.com/user-attachments/assets/400327c8-f87c-485d-82ab-58187229d8c5" />

Maksimum değer , minimum değer ve fark değeri bulunan MATLAB Function:

<img width="730" height="550" alt="image" src="https://github.com/user-attachments/assets/f83fb143-29c6-4616-b18b-2629881cef98" />

Daha sonra Cuk dönüştürücüde sürekli ve kesintili iletim arasındaki sınırı incelemek için L1 ve L2 bobinlerinin kritik değerlerini MATLAB ile hesapladım. 12 V giriş, 0,25 doluluk oranı, 25 kHz anahtarlama frekansı ve 3,2 Ω yük için L1 = 144 µH (L1_kritik=(R*(1-D)^2)/(2*D*f)) , L2 = 48 µH (L2_kritik=(R*(1-D))/(2*f)) elde ettim. Ortalama değerleri Mean bloklarıyla kontrol ettim.

<img width="1305" height="560" alt="image" src="https://github.com/user-attachments/assets/1a2f940d-81b0-4ba8-a4fc-85747623fb3b" />

Bu hesapladığım L1 ve L2 değerlerini Simulink modeline uygulayıp bobin akımlarının her periyotta sıfıra indiğini ve hemen yeniden yükseldiğini Scope üzerinde gözlemledim.

L1 bobininin sınırda çalıştığı gözlemlendi:

<img width="1917" height="891" alt="image" src="https://github.com/user-attachments/assets/57412e84-9c4c-438b-9a08-3e4db7713f83" />

L2 bobininin sınırda çalıştığı gözlemlendi:

<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/44152f85-b619-41cd-8b45-1a6fe81be180" />

Cuk dönüştürücünün çıkış gerilimini değişken referans durumlarında istenen seviyede sabit tutmak ve dinamik referans sinyallerini takip ettirmek amacıyla kapalı çevrim bir geri besleme (feedback) kontrol sistemi tasarladım. MATLAB/Simulink ortamında ayrık zamanlı (discrete-time) kontrolcü kullanılarak sistemin dinamik yanıtını (transient response) analiz ettim.

<img width="1790" height="450" alt="image" src="https://github.com/user-attachments/assets/01bb2666-5b61-43a3-b65e-5185b5a72619" />

Sistemin kararlılığını ve kontrolcünün tepki süresini test etmek için Signal Builder bloğu ile kademeli olarak değişen zorlu bir referans profili oluşturulmuştur.

Uygulanan Gerilim Profili: 14V $\rightarrow$ 10V $\rightarrow$ 15V $\rightarrow$ 13V $\rightarrow$ 20V (0.5 saniyelik zaman aralıklarıyla).

<img width="737" height="722" alt="222" src="https://github.com/user-attachments/assets/27758e21-d79e-4c5f-b427-2e8effaa5230" />

Çıkış gerilimi osiloskop grafiğinde net bir şekilde görüldüğü üzere, sistem her gerilim adımında (step) hızlı bir dinamik yanıt vermiş, kısa süreli bir aşım/salınım sonrasında yeni referans değerine kararlı bir şekilde oturmuştur.

<img width="1918" height="897" alt="223" src="https://github.com/user-attachments/assets/67e1b28c-3585-488f-806a-d895281c8ab1" />


