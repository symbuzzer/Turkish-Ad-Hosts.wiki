> ## Kurulum:  
> > 1. AdGuard hesabınız yoksa öncelikle [hesap oluşturun](https://adguard-dns.io/dashboard/auth).  
> > 2. Hesabınızı oluşturduktan sonra hesabınıza [giriş yapın](https://adguard-dns.io/tr/dashboard/auth).  
> > 3. [Sunucu ayarları > Engel listelerini yönet > TUR: Turkish Ad Hosts](https://adguard-dns.io/tr/dashboard/settings/blocklist?retention=HOURS_24) seçeneğini aktifleştirin.   
> > 4. Son olarak cihazınıza/yazılımınıza göre aşağıdaki yönergeleri takip edin:  
> > > * **iOS cihazınız** için [AdGuard DNS > Sunucu ayarları > Bağlı Cihazlar > Yeni cihaz bağla](https://adguard-dns.io/dashboard/settings) bölümünden iOS'u seçerek herhangi bir cihaz adı seçip ilerleyin. Gelen sayfadaki "Bir yapılandırma profili kullan" seçeneğini seçerek buradaki adımları takip edin.  
> > > * **Android cihazınız** için [AdGuard DNS > Sunucu ayarları > Bağlı Cihazlar > Yeni cihaz bağla](https://adguard-dns.io/dashboard/settings) bölümünden Android'i seçerek herhangi bir cihaz adı seçip ilerleyin. Gelen sayfadaki "AdGuard DNS'i el ile yapılandır" seçeneğini seçerek buradaki adımları takip edin.  
> > > * **Chrome tabanlı tarayıcılar** için [AdGuard DNS > Sunucu ayarları > Bağlı Cihazlar > Yeni cihaz bağla](https://adguard-dns.io/dashboard/settings) bölümünden Windows'u seçerek herhangi bir cihaz adı seçip ilerleyin. Gelen sayfadaki "DNS sunucu adreslerini kullanma" seçeneğini seçerek "DNS-over-HTTPS" seçeneğinin altındaki DNS adresini kopyalayın. Sonrasında tarayıcıdan **chrome://settings/security** sayfasını açın ve buradaki "Güvenli DNS kullan" seçeneği aktifleştirerek aşağısındaki "özel" seçeneğini seçerek kopyaldığınız DNS adresini buraya yapıştırın.  
> > > * **Android TV, Smart TV, Oyun Konsolları** için benzer şekilde yeni cihaz oluşturup DNS adresi alarak cihazınızda ilgili yere yazmanız gerekmektedir.  
  
> ## Güncelleme:  
> > * AdGuard DNS hesabını bir kere oluşturmanız, engel listesinden Turkish Ad Hosts'u seçmeniz ve cihazınıza özel DNS kurulumunu bir kere yapmış olmanız yeterli. Güncellemeler doğrudan kullandığınız cihazınıza yansıyacaktır.
  
> ## Kaldırma:  
> > * **iOS cihazınız** için "Ayarlar > Genel > Profiller" kısmından gerekli konfigurasyonu kaldırın.  
> > * **Android cihazınız** için DNS ayarını "özel"den "otomatik"e ayarlayın.  
> > * **Chrome tabanlı tarayıcılar** için tarayıcıdan **chrome://settings/security** sayfasını açın ve buradaki "Güvenli DNS kullan" seçeneği de-aktifleştirin veya "özel" seçeneği yerine orada tanımlı diğer DNS seçeneklerini seçin.  
> > * **Android TV, Smart TV, Oyun Konsolları** için cihazınıza girmiş olduğunuz DNS adreslerini silmeniz gerekmektedir.  
> > * AdGuard DNS'i kullanmaya devam etmek, ancak sadece Turkish Ad Hosts'u kaldırmak istiyorsanız, [Sunucu ayarları > Engel listelerini yönet > TUR: Turkish Ad Hosts](https://adguard-dns.io/tr/dashboard/settings/blocklist?retention=HOURS_24) seçeneğini deaktifleştirmeniz gerekmektedir.
