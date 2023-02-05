## Manuel kurulum ve manuel güncelleme  
> Uyarılar:  
> > - Bu işlemler sonucunda eğer daha önce yüklemişseniz eski hosts dosyası kayıtlarınız silinir!  
  
> Yükleme:  
> > - [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından son sürüm "hosts" dosyasını indirin.  
> > - İndirdiğiniz "hosts" dosyasını Windows bilgisayarınızdaki "Bilgisayarım > C:\Windows\System32\drivers\etc" klasöründeki "hosts" dosyasının üzerine yazın.  
> > - Windows'u yeniden başlatmanıza gerek yoktur.  
  
> Güncelleme:  
> > - Belirli aralıklarla [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından güncellemeleri kontrol etmeniz ve buradaki en güncel "hosts" dosyasını indirerek yukarıdaki yükleme işlemini tekrarlamanız gerekmektedir.  
  
> Kaldırma:  
> > - Windows bilgisayarınızdaki "Bilgisayarım > C:\Windows\System32\drivers\etc" klasöründeki "hosts" dosyasını silin.  
> > - Windows sistemi orijinal hosts dosyasını daha sonra otomatik olarak oluşturacaktır.  
  
-------------------------------
## Otomatik kurulum ve otomatik güncelleme
> Uyarılar:  
> > - Bu işlemler sonucunda eğer daha önce yüklemişseniz eski hosts dosyası kayıtlarınız silinir!
> > - Bu scripti kullanmanız halinde, Windows'u her başlattığınızda, eğer hosts dosyası güncellenmişse script güncelleme işlemi için sizi karşılar!    
  
> Yükleme:  
> > - [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) sayfasından son sürüm "turkish-ad-hosts-windows.bat" dosyasını indirin ve çift tıklayarak çalıştırın.  
> > - Script ilk çalıştırmada Github'taki en güncel "hosts" dosyasını bilgisayarınıza indirip gerekli yere kopyalayacaktır.  
  
> Güncelleme:  
> > - Windows'u her çalıştırdığınızda script otomatik olarak gerekli güncellemeleri gerçekleştirecektir. Eğer herhangi bir güncelleme yoksa, herhangi bir arayüzle karşılaşmayacaksınız. Eğer bir güncelleme mevcutsa script Windows başladığında sizi karşılayacak.  
> > - Ayrıca manuel olarak güncellemeleri kontrol etmek ve yüklemek isterseniz, Başlat menüsünde yer alan "Turkish-Ad-Hosts" kısayolunu çalıştırmanız yeterli.  
  
> Kaldırma:  
> > - Windows bilgisayarınızdaki "Bilgisayarım > C:\Users\ %kullanıcıadınız%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup" klasöründeki "startup.bat" dosyasını silin.  
> > - Windows bilgisayarınızdaki "Bilgisayarım > C:\Windows\System32\drivers\etc" klasöründeki "hosts" dosyasını silin.  
> > - Windows sistemi orijinal hosts dosyasını daha sonra otomatik olarak oluşturacaktır.  