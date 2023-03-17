## Manuel kurulum ve manuel güncelleme  
> ### Uyarılar:  
> > - Bu işlemler sonucunda eğer daha önce yüklemişseniz eski hosts dosyası kayıtlarınız silinir!  
  
> ### Yükleme:  
> > - [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından son sürüm "hosts" dosyasını indirin.  
> > - İndirdiğiniz "hosts" dosyasını Linux bilgisayarınızdaki "etc/" klasöründeki "hosts" dosyasının üzerine root yetkisiyle yazın.  
> > - Linux'u yeniden başlatmanıza gerek yoktur.  
  
> ### Güncelleme:  
> > - Belirli aralıklarla [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından güncellemeleri kontrol etmeniz ve buradaki en güncel "hosts" dosyasını indirerek yukarıdaki yükleme işlemini tekrarlamanız gerekmektedir.  
  
> ### Kaldırma:  
> > - Linux bilgisayarınızdaki "etc/" klasöründeki "hosts" dosyasını silin.  
> > - Linux sistemi orijinal hosts dosyasını daha sonra otomatik olarak oluşturacaktır.  
  
-------------------------------
## Otomatik kurulum ve otomatik güncelleme
> ### Uyarılar:  
> > - Bu işlemler sonucunda eğer daha önce yüklemişseniz eski hosts dosyası kayıtlarınız silinir!   
  
> ### Yükleme:  
> > - [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından son sürüm "turkish-ad-hosts-linux.sh" dosyasını indirin ve çift tıklayarak çalıştırın veya terminali açıp şu komutları girin:  
> >   * "chmod +x ./turkish-ad-hosts-linux.sh"
> >   * "./turkish-ad-hosts-linux.sh"  
> > - Script ilk çalıştırmada Github'taki en güncel "hosts" dosyasını bilgisayarınıza indirip gerekli yere kopyalayacaktır.  
  
> ### Güncelleme:  
> > - Linux'u her çalıştırdığınızda script otomatik olarak gerekli güncellemeleri gerçekleştirecektir.  
> > - Ayırca terminalden "etc/turkish-ad-hosts-linux.sh" komutuyla veya "etc/" klasöründeki "turkish-ad-hosts-linux.sh" dosyasını çift tıklayarak manuel olarak güncelleyebilirsiniz.  
  
> ### Kaldırma:  
> > - Linux bilgisayarınızdaki "/etc/profile.d/" klasöründeki "turkish-ad-hosts-linux.sh" dosyasını silin.  
> > - Linux bilgisayarınızdaki "etc/" klasöründeki "hosts" dosyasını silin.  
> > - Linux sistemi orijinal hosts dosyasını daha sonra otomatik olarak oluşturacaktır.  