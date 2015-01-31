Activity sınıfı, bir android uygulamasının arayüz sunumunu gerçekleştiren sınıftır. Her Activity kullanıcı ile etkileşime geçecek bir grafiksel kullanıcı arayüzü sunar. Bir uygulama bir çok Activity'den oluşabilir ve bu Activity'ler birbirleri ile geçiş ve veri transferinde bulunabilirler.  
  
![Activity Yaşam Döngüsü](http://developer.android.com/images/activity_lifecycle.png)  
*Activity Yaşam Döngüsü*  
  
Bir Activity, sistem tarafından belirlenmiş bir yaşam döngüsüne sahiptir; ve sistemin belirlediği durumlarda, belirli methodları tetikleyecek şekilde dizayn edilmiştir. Bu durumlar methodlar şu şekildedir;  
+ **onCreate(Bundle savedInstanceState):** Activity oluşturulduğu zaman çağırılır. Arayüz oluşturulma ve arayüze verilerin eklenmesi bu durumda yapılmalıdır. Ayrıca eğer Activity bir şekilde durdurulduysa, durdurulduğu zamanki halini parametre içinde gönderir ve geliştiricinin buna uygun olarak verileri tekrar yüklemesine gerek kalmadan, eski duruma ulaşmasında yardımcı olur.  
+ **onStart():** Oluşturulan Activity kullanıcı tarafından görünür hale geldiği zaman tetiklenir. Çalıştırıldıktan sonra eğer uygulama ön tarafta (foreground) çalışıyorsa onResume(), eğer çalışması durduysa onStop() methodu tetiklenir.  
+ **onResume():** Kullanıcının Activity arayüzü ile etkileşime geçebileceği zaman tetiklenir. Bu methoddan sonra, kullanıcı uygulama içerisinde herhangi bir etkileşimde bulunabilir.
+ **onPause():** Activity ön taraftan, ara verme konumuna geçtiği zaman tetiklenir. Bu durum uygulamanın Home butonuna basılarak görünmez hale gelmesi ile ya da başka bir Activity'nin ön tarafta çalışma konumuna geçmesi ile gerçekleşir. Bu method içerisinde, verilerin kaydedilmesi ve ön yüzdeki bazı materyallerin (dialog, animation gibi) durdurulması gerçekleştirilir.  
+ **onStop():**  Activity'nin ön taraftan arka konuma geçmesi ile gerçekleşir ve onPause() methodundan sonra tetiklenir.  
+ **onDestroy():** Activity kapatıldığı (finish()) zaman tetiklenmektedir.  
  
### Referanslar
+ [Android Developers: Activity](http://developer.android.com/reference/android/app/Activity.html)