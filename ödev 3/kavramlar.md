Polling ve Interrupt

    * Bir butonu while döngüsünde sürekli okumak (polling) ile interrupt kullanmak arasındaki fark nedir? Hangisi işlemciyi daha verimli kullanır, neden?
        
        Polling: işlemcinin belli aralıklarla bir olayın gerçekleşip gerçekleşmediğini kontrol etmesidir. Örneğin bir tuşa basılması gibi. işlemci belli aralıklarla durmadan kontrol sinyalleri gönderir. eğer 2 sinyal arasında istenilen olay gerçekleşmişse işlemci yapması gereken işi yapar ve kontrol sinyali göndermeye devam eder.

        Interrrupt: Olay sinyalinin sadece olay olduğu an işlemciye gönderirilip işlemcinin yaptığı işi o an için durdurmasıdır. Interrupt kullanılan durumlarda işlemci sürekli kontrol sinyalleri göndermez.

        İki yöntemin de verimli olduğu durumlar vardır. Polling yöntemi; periyodik, sürekli kontrol gerektiren veya basit sistemlerde daha verimli olabilir. Interrupt olayın gerçekleşme aralığının daha belirsiz olduğu, sürekli kontrol gerektirmeyen karmaşık sistemlerde kullanılması işlemci için daha verimli olacaktır.

    * EXTI (External Interrupt) nedir? Bir interrupt geldiğinde işlemci ne yapar, ISR (Interrupt Service Routine) nedir?
        
        EXTI: Karta dışardan gelen sinyaller ile interrupt sinyali oluşturmasını sağlayan donanımdır.

        Bir interrupt geldiğinde işlemci ne yapar? : Bir interrupt sinyali işlemciye ulaştığında işlemci o an yaptığı işlemi boş bir bellek alanına kaydeder. Ardından interrupt sinyali ile yapması gereken işi yapıp belleğe kaydettiği işi yapmaya devam eder.

        ISR: Bir interrupt sinyali geldiğinde işlemcinin yürütmesi gereken fonksiyonlara ISR (interrupt service routine)denir.;

    * ISR içinde neden uzun işlemler yapılmaz?: 
        
        ISR, işlemcinin o an yaptığı işi duraklattığından ötürü ISR ile uzun işlemler yaptırmak verimliliği düşürebilir. İşlemcinin o an yaptığı işin gecikmesi tüm sistemi etkileyeceğinden ötürü ISR ile uzun işlemler yaptırmak yerine gelen sinyal işaretlenir (örneğin flag atanır.) işlemci genel akış içerisinden zamanı geldiğinde bu duruma bakar ve asıl işlemi o zaman çalıştırır.

    * volatile anahtar kelimesi nedir, interrupt ile paylaşılan değişkenlerde neden kullanılır?
        
        volatile: Bir değişkenin değerinin program dışından gelen bir etki ile değişebileceğini (algoritma akışında olmayan bir yol) belirtir. Örneğin bir anahtarın açık ve kapalı olma durumlarında farklı işlemler yaptıracaksak ve bu açık/kapalı olma durumlarını  interrupt yoluyla inceliyorsak kodumuzadaki anahtarların durum değişkenleri voletile hale getirmemiz gerekir. 

Buton Zıplaması (Bounce)
    
    * Mekanik bir butona bir kez bastığımızda işlemci neden birden fazla basış görebilir?
        bir butonun içinde iki metal parça bulunur. bir tuşa basınca bunlar temas eder. Bu temas sırasında metal parçalar titreşip birbirlerine birden fazla kez değebilirler. Bu işlemciye 1 sinyal yerinde 1den fazla sinyal gitmesine sebep olur
    * Yazılımsal debounce nasıl yapılır?
        Timer yöntemi: butondan her değişimi geldiğinde timer yeniden başlatılır. timer süresi dolunca da sinyal durumu kontrol edilir.
        timestamp yöntemi: ilk sinyal oluştuğunda bir süre belirlenir ve o sürenin ardından buton durumu kontrol edilir.

UART Seri Haberleşme:
    * UART çerçevesi nasıl görünür? Start bit, data bit, parity ve stop bit nedir?
        UART: iki elektronik cihazın seri haberleşmelerini sağlayan bir iletişim yoludur.

        UART çerçevesi: başlangıç biti, veri bitleri ve bitiş bitinden oluşur.
        
        Başlangıç biti: iletişim yokken 1 iken iletişim olduğu durumlarda 0'a eşitlenir. Bu dönüşümün sebebi alıcıya, bir iletişimin başladığını belirtmek içindir.

        Veri bitleri: Verilerin olduğu bitlerdir.

        Parity bit: Hata tespit bitidir. veri bitlerindeki 1'lerin sayıslarının çiftlik veya teklik durumlarını kaydeder. Alıcı parity bitine göre veride hata olup olmadığını anlayabilir. Ama ikiden fazla bitte değişim meydana gelirse parity biti işe yaramamış olur.

        Stop biti: çerçevenin bittiğini belirtir. değeri 1'dir.
    
    * Baud rate nedir? İki tarafın baud rate'i farklı olursa ne olur?
        
        Baud rate: 1 saniyede gödnerilen sinyali belirtir. 

        İki tarafın baud rate'lerinin farklı olma durumu: Eğer iki tarafın baud rate'leri (bps) farklı olursa iletişim sırasında hatalar oluşabilir. Örneğin: bitler yanlış okunabilir, gelen karakter bozulur. 
    
    * TX ve RX hatları nasıl bağlanır?

        TX: Transmit, yani veri gönderme hattı.

        RX: Reciever, yani ver, alma hattı.

        Bağlanma şekli: İki cihazın TX ve RX uçları ters bağlanır. Yani TX1-RX2 ve RX1-TX2 şeklinde. Veri önce veri gönderme hattından çıkar ve diğer cihazın veri  alma hattına girer

    *Nucleo kartlarda bilgisayarla haberleşme hangi yoldan (ST-Link Virtual COM Port) yapılır?

        ST-Link: STM32 kartının tüm kısmından boşluklarla ayrı olan küçük kısmıdır. Bu kısım bilgisayardan gelen kodu debug edip hata ayıklama işlemi yapar ve bu kodu asıl mikroişlemciye aktarır.

        Virtual COM Port: Bir bilgisayarın seri haberleşme yapabilmesi için com port'a ihtiyacı vardır. ST-link usb ile bilgisayara bir seri port sunar. Bu sayede UART yoluyla kart bilgisayar arasında seri haberleşme sağlanmış olur. 
