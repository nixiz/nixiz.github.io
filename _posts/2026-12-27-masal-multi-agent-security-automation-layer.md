---
layout: post
title: MASAL - Multi-Agent Security Automation Layer
subtitle: Ev Ağı ve Homelab İçin Çok Ajanlı Güvenlik Otomasyonu
thumbnail-img: /assets/img/masal/nihai-mimari.svg
share-img: /assets/img/masal/nihai-mimari.svg
nav-short: true
comments: true
readtime: true
show-avatar: false
language: tr
tags: [Python, yazılım, LLM, smolagents, agentic-ai, homelab, network-security]
---

Evdeki televizyonunuz Git repolarınızı tuttuğunuz sunucuya bağlanmaya çalışsa haberiniz olur muydu?

Sanırım “Televizyonun Git sunucusuyla ne işi var?” diye düşünenleriniz kadar, “Senin evde Git sunucusuyla ne işin var?” diye düşünenleriniz de olacaktır. :)

Git repolarımı tuttuğum Gitea, evde kurduğum homelab’de çalıştırdığım servislerden sadece bir tanesi. Günlük olarak kullandığım bu servislerin birçoğunu evin dışındayken de kullanabilmek için internete açıyorum. Her ne kadar bu işi Cloudflare üzerinden yapıyor olsam da bir süredir aklımı kurcalayan bir soru vardı: **Dışarıya açtığım uygulamalardan bir tanesi hacklenmiş olsa bunu nasıl anlayabilirim?**

Bir de evde kullandığım IoT cihazları var. Örneğin Jellyfin üzerinden bir film izlerken televizyonumun filmin bulunduğu sunucuya bağlanması gayet doğal. Peki, aynı televizyon bir anda daha önce hiç haberleşmediği bir adrese veri göndermeye ya da evdeki diğer cihazlara teker teker bağlanmaya çalışırsa? Acaba son yazılım güncellemesiyle televizyona yeni bir özellik mi geldi, yoksa televizyonum mu hacklendi?

Bu sorulara cevap verebilmek için öncelikle ev ağımdaki cihazların ne zaman, hangi adreslerle ve ne sıklıkla haberleştiklerini bilmem gerekiyordu. Ağ trafiğini sürekli izlemek için [Suricata](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html)’yı, Suricata’nın oluşturduğu alarmları ve olay kayıtlarını inceleyebilmek için de [EveBox](https://evebox.org/docs/api/)’ı kurdum.

Şimdi televizyonumuzun gece saat üçte Gitea’ya bağlanmaya çalıştığını ve Suricata’nın bu bağlantıyı kaydettiğini varsayalım. EveBox’ı açıp televizyonun IP adresiyle bir sorgu yaptığımda bu kaydı görebilirim. Peki, sabah kalktığımda **televizyonun IP adresiyle sorgu yapmam gerektiğini** nereden bileceğim?

Suricata’yı 7 gün 24 saat çalıştırabilirim; ancak benim 7 gün 24 saat EveBox’ın başında oturmam pek mümkün değil. Bunun üzerine ev ağım için SOC (*Security Operations Center*) benzeri bir yapı kurup izleme ve inceleme işlerini nasıl tam otonom hâle getirebileceğimi düşünmeye başladım.

Bir süredir de *Agentic AI* konusunu kendi ajanlarımı ve bu ajanların kullanacağı araçları (*tool*) yazarak öğrenmek istiyordum. EveBox’ı açtığımda benim yaptığım sorguları bir ajana yaptırabilir miyim? Bu ajan, bağlantıyla ilgili paketleri incelemeye ihtiyaç duyduğunda, paket analizi için yazdığım bir başka ajanı çalıştırabilir mi?

İşte bu yazıda sizlere, bu sorulara cevap ararken geliştirmeye başladığım **MASAL**’ı (*Multi-Agent Security Automation Layer*) ve `smolagents` kütüphanesini kullanarak kendi ajanlarımı nasıl yazdığımı anlatmak istiyorum. MASAL’ın Türkçe açılımı da *Merkezi Ağ Savunma ve Analiz Laboratuvarı*.

![MASAL’da L0 sensör kontrolü, L1 alarmları, L2 ve L3 bulguları ve gerektiğinde Zeek ile paket analizi yapılan L8 vaka incelemesi.](/assets/img/masal/katmanlar.svg)

*MASAL’da L0–L3 katmanları ağı sürekli izliyor. Belirlediğim koşullar sağlandığında L8 incelemesi ben bilgisayarın başında olmasam da başlayabiliyor. Paketlere ihtiyaç duyulursa `zeek_analyst` ajanı, varsa ilgili PCAP dosyasını Zeek ile inceleyip sonucu geri gönderiyor. Bir IP adresinin engellenmesi gibi işlemleri ise benim onaylamam gerekiyor.*

## Evde bu kadar sunucuyla ne yapıyorsun?

Aslında evde bir tane mini PC’m var. MSI Cubi 5 üzerine [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) kurdum. Dolayısıyla sunucularımın büyük bir kısmı aynı bilgisayarın içerisinde çalışıyor.

Örneğin telefonumdaki fotoğrafları yedeklemek için Immich’i, film izlemek için Jellyfin’i, bütçe takibi için de Actual Budget’ı kullanıyorum. Bu uygulamaları Proxmox üzerinde oluşturduğum bir Ubuntu Server sanal makinesinde Docker container’ları içerisinde çalıştırıyorum. Git repolarımın bulunduğu Gitea ise ayrı bir LXC container’ında çalışıyor. Gitea’ya gönderdiğim kodu derleyen runner da yine Ubuntu sanal makinesinin içerisinde.

DNS sorguları için Pi-hole, reverse proxy olarak da Nginx kullanıyorum. Her ikisi için ayrı birer LXC oluşturdum. Evdeki ağa bağlanmak için de WireGuard kullanıyorum.

![MSI Cubi 5 üzerindeki Proxmox, LXC ve Ubuntu VM servisleri, switch, Raspberry Pi 5 sensörü ve Wifi Mesh üzerinden bağlanan TV, IoT cihazları, telefon ve PC.](/assets/img/masal/homelab.svg)

*Homelab’imdeki servislerin yerleşimi. Kesik çizgi, seçtiğim portların trafiğini Raspberry Pi’ye kopyalamak için planladığım bağlantıyı gösteriyor. MASAL Core’u çalıştığı fiziksel makineden bağımsız olarak çizdim.*

Şimdi Ubuntu sanal makinemin bir saat içerisinde internetten birkaç GB veri indirdiğini varsayalım. Gitea’ya yeni bir proje göndermiş ve runner bu projenin bağımlılıklarını indirmiş olabilir. Aynı makinede çalışan başka bir uygulama da bu veriyi indirmiş olabilir. Router’ın bana hangi IP adresinin ne kadar veri indirdiğini söylemesi, bu iki durumdan hangisinin gerçekleştiğini anlamam için yeterli olmayacaktır.

İlk etapta bu bağlantıları, her yeni kurduğum uygulamaya ayrıca bir şeyler eklemek zorunda kalmadan izleyebilmek istiyordum.

## Hazır Sistemler

Araştırırken [Security Onion](https://docs.securityonion.net/en/3/main/hardware/)’ın bir alarmdan yola çıkarak ilgili paketlere kadar gidebilmesi oldukça hoşuma gitti. Ancak sensör olarak kullanmayı düşündüğüm bilgisayar 8 GB belleğe sahip bir Raspberry Pi 5 ve Security Onion 3 ARM mimarisini desteklemiyor. [Wazuh](https://documentation.wazuh.com/current/quickstart.html)’un da 1–25 agent için tek makinede önerdiği 8 GB RAM, benim Raspberry Pi’nin bütün belleği. Bu arada Wazuh’un burada bahsettiği agent, izlemek istediğimiz makineye kurduğumuz uygulama.

[Tracecat](https://docs.tracecat.com/overview/introduction) ile de ajanları ve araçları kullanarak iş akışları oluşturabiliyorsunuz. İşin açıkçası benim en çok merak ettiğim kısım da burasıydı. **Yazdığım bir fonksiyonu bir ajana nasıl kullandırabilirim? Peki ya aynı fonksiyonu bir başka ajanımın da kullanmasını istersem?** Sanırım hazır bir uygulama bulmuş olsam da bu kısmını yine kendim yazmaya çalışacaktım.

## Ev Ağındaki Trafiğin İzlenmesi

Kendi çözümümü yazmaya karar verdikten sonra ilk çözmem gereken problem, ev ağımdaki trafiği sensör olarak kullanacağım Raspberry Pi’ye nasıl ulaştıracağımdı. Bilgisayarınızı bir switch’e bağlayıp ağ arayüzünü dinlemeye başladığınızda diğer portlar arasındaki trafiği göremezsiniz. Bunun için switch üzerinde izlemek istediğim portlardan geçen paketlerin birer kopyasını Raspberry Pi’nin bağlı olduğu porta yönlendirmeyi planladım; bu işleme *port mirroring* deniyor.

Ancak *port mirroring* tek başına evdeki bütün trafiği görmemi sağlamıyor. Gitea ile runner örneğine geri dönelim: Gitea’nın çalıştığı LXC ile Ubuntu sanal makinesi Proxmox içerisindeki aynı sanal bridge’e bağlıysa, runner’ın Gitea’dan kodu alırken oluşturduğu trafik fiziksel switch’e hiç uğramayabilir. Aynı runner’ın internetten indirdiği bir paketi bu bağlantı üzerinden görebilirim; fakat gördüğüm kaynak IP’si Ubuntu sanal makinesine aitse, o bağlantıyı hangi container’ın açtığını öğrenmek için hâlâ makine üzerindeki bir kayda ihtiyacım vardır. Bu ayrımı uygulamada da yapmak gerekiyor; bir paketi görmemiş olmam, o paketin gönderilmediği anlamına gelmiyor.

Sensöre ulaşan trafiği sürekli incelemek için Raspberry Pi üzerinde Suricata’yı ve olay kayıtlarını tutan EveBox’ı çalıştırıyorum. Suricata’nın ürettiği alarm, bağlantı, DNS, HTTP ve TLS kayıtlarına EveBox’ın API’si üzerinden erişip bunları SQLite üzerinde saklayan servise ise **MASAL Core** adını verdim. Core’u FastAPI kullanarak Python ile yazdım. Biraz sonra ekran görüntülerini göreceğiniz Textual tabanlı terminal arayüzü (TUI) ve Typer tabanlı komut satırı istemcisi (CLI) HTTP üzerinden aynı servisle haberleşiyor; böylece terminali kapattığım zaman ağ trafiğini izleyen uygulamayı da kapatmış olmuyorum.

Peki, paketlerin içeriğini incelemek istediğimde ne yapıyorum? Daha önce Raspberry Pi üzerinde [Zeek](https://zeek.org/) ile küçük bir deneme yapmış, Zeek’in ürettiği kayıtları Broker üzerinden alıp Python’da toplamayı denemiştim. Güncel kurguda ise Raspberry Pi’de paketleri yazmak için 20 GB’lık döngüsel bir alan ayırdım; bu alan dolduğunda eski kayıtların üzerine yazılıyor. Bir olayın detayını incelemem gerektiğinde, paketler hâlâ mevcutsa [EveBox üzerinden ilgili PCAP dosyasını](https://evebox.org/docs/pcap/) alıp Zeek’i MASAL Core’un çalıştığı makinede ağ erişimi kapalı bir Docker container’ı içerisinde çalıştırabiliyorum.

Burada 20 GB’lık alanın kaç saatlik trafiğe karşılık geldiğini merak edebilirsiniz. Saniyede ortalama 10 Mbit veri kaydediyorsak, dosya formatının getirdiği ek yükü ihmal ettiğimizde, yaklaşık 4 saat 27 dakikalık yerimiz var. 100 Mbit’te ise bu süre 27 dakikanın altına düşüyor. Sabah gördüğüm bir alarmın geceye ait paketlerini bulabileceğimin hiçbir garantisi yok; otomatik incelemenin benim için önemli olmasının sebeplerinden birisi de bu.

## Her dakika son bir dakikaya bakarsak neyi kaçırırız?

Yazının başındaki televizyon örneğine geri dönelim. Diyelim ki televizyonumuz her beş dakikada bir, o güne kadar hiç bağlantı kurmadığı bir adrese az miktarda veri gönderiyor. Son bir dakika içerisinde kaç byte veri gönderdiğini kontrol eden kodumuz, her çalıştığında gayet makul sonuçlar üretebilir. Aynı cihazın son bir haftalık trafiğine baktığımızda ise bu adresin ilk kez bugün kullanıldığını görebiliriz.

Bir de yazdığımız kontrol tam bir dakika sonra çalışamazsa ne olacak? Örneğin saat 12.00’de sorgumuzu tamamladık. İkinci sorgumuz 12.01.20’de çalıştı. Her seferinde son 60 saniyeyi sorguluyorsak aradaki 20 saniyeye bir daha hiç bakmayacağız.

Bu iki problemin çözümleri farklı. İlkinde aynı veriyi farklı zaman aralıklarında değerlendirmemiz gerekiyor. İkincisinde ise hangi zamana kadar olan veriyi eksiksiz aldığımızı bilmemiz gerekiyor. DNS kayıtlarını eksiksiz almışken bağlantı kayıtlarını aldığım sorgu yarıda kesilmiş olabilir. Dolayısıyla bu bilgiyi de her kayıt tipi için ayrı ayrı tutuyorum.

Peki, bu kayıtları aldıktan sonra hangi kontrolleri yapıyorum? Yazının başındaki şekilde gördüğünüz katmanlara biraz daha yakından bakalım.

**L0** her 30 saniyede bir sensörün durumunu kontrol ediyor. EveBox API’sine erişebiliyor muyum, Suricata’nın istatistikleri güncel mi, paket kaybı var mı? Bir saattir hiç alarm üretmeyen bir sensörün çalışıp çalışmadığını da bilmek istiyorum.

**L1** alarmları canlı olarak dinliyor. Ayrıca dakikada bir kontrol sorgusu yapıyor. Canlı olarak aldığım bir alarm, biraz sonra yaptığım sorgudan da dönebilir. Aynı olayı iki kere saymamak için olayın kimliğine bakıyorum. Aynı kurala takılan iki ayrı olay varsa bu sefer ikisini de sayıp aynı grupta gösterebiliyorum.

**L2** her beş dakikada bir son 15 dakikayı inceliyor. Örneğin dışarıya gönderilen veri miktarını değerlendirirken önceki 24 saati de dikkate alıyor. 

**L3** ise her 15 dakikada bir son bir saati önceki yedi günle karşılaştırıyor.

![EveBox üzerinden paralel okunan L0 sensör sağlığı, L1 alarm triyajı ve telemetri özetlerinden L2 ve L3 bulgularına, oradan da inceleme kuyruğu ile L8 vaka incelemesine uzanan akış.](/assets/img/masal/l0-l3-l8-akisi.svg)

*L0, L1 ve telemetri toplayıcısı birbirini beklemeden paralel çalışır. L2 ve L3’ün bulgu üretmesi için L1’de alarm oluşması gerekmez; yüksek riskli bulgular doğrudan L8 inceleme kuyruğuna girebilir.*

Burada özellikle belirtmek istediğim bir detay var. L2 ve L3’ün çalışması için L1’de bir alarm oluşmasına gerek yok. Örneğin televizyonumun evdeki tek bir sunucuya bağlanmasıyla kısa bir süre içerisinde evdeki birçok farklı IP adresine ve porta bağlanmaya çalışması arasında benim açımdan oldukça büyük bir fark var. Bu bağlantıların her biri ayrı ayrı incelendiğinde herhangi bir Suricata kuralına takılmayabilir.

![MASAL Monitor’da L0 healthy, L1 300 events, L2 0 new, L3 learning ve gruplandırılmış alarmlar.](/assets/img/masal/monitor.png)

***Monitor** ekranında L0’ın sağlıklı çalıştığını, L2’nin bulgu ürettiğini ve L3’ün hâlâ veri topladığını aynı anda görebiliyoruz. Yerel adresleri gizledim.*

Ekranda gördüğünüz `learning` ifadesi biraz yanıltıcı olabilir. Burada karşılaştırma yapabileceğim kadar veri birikmesini bekliyorum. Varsayılan ayarlarla L3’ün önceki yedi günün her birinden örnek almış ve toplamda en az 135 saatlik veri toplamış olması gerekiyor. DNS için bu koşul sağlanmışken bağlantı kayıtları için henüz sağlanmamış olabilir.

L0’dan L3’e kadar olan kontrollerin tamamı, yerel dil modeli servisimi kapatsam da çalışmaya devam ediyor.

## smolagents ile kendi ajanımızı yazalım

Buraya kadar dil modeline hiç ihtiyaç duymadık. Peki, bir alarmı incelerken bağlantıyla ilgili paketlere de bakmak gerektiğine kim karar verecek? Diyelim ki bu kararı bir ajana bıraktık. Bu ajan paketleri nasıl alacak, Zeek’i nasıl çalıştıracak?

Ajanlarımı geliştirmek için Hugging Face’in [smolagents](https://huggingface.co/docs/smolagents/en/reference/agents) kütüphanesini kullandım. Örneği basit tutmak adına paket analizi kısmını biraz sonraya bırakalım. Önce bir IP adresine `ping` atabilen bir ajan yazalım. Daha sonra da bu ajanı, **Agent Chat**’e yazdığım istekleri karşılayan `chat_coordinator` ajanına kullandıralım. Aşağıdaki örneği `smolagents==1.26.1` ile çalıştırabilirsiniz.

`ping` işlemini gerçekleştiren bir fonksiyonumuz olduğunu varsayalım. Bu fonksiyonu ajanımıza kullandırabilmek için [`Tool`](https://huggingface.co/docs/smolagents/en/reference/tools) sınıfından türeyen bir sınıf yazalım.

```python
from smolagents import Tool

class PingHostTool(Tool):
    name = "ping_host"
    description = "Measure ICMP loss for a single IP address."
    inputs = {"target": {"type": "string", "description": "One IP address."}}
    output_type = "object"

    def __init__(self, ping):
        super().__init__()
        self.ping = ping

    def forward(self, target: str) -> dict:
        return self.ping(target)
```

Yukarıdaki sınıfın `forward` metoduna baktığımız zaman, constructor üzerinden aldığımız fonksiyonu çağırmaktan başka bir şey yapmadığını görüyoruz. Peki, geri kalan tanımlamalara neden ihtiyacımız var?

Siz bir fonksiyonu kullanacağınız zaman ismine, aldığı parametrelere ve ne iş yaptığına bakıyorsunuz. Benzer şekilde, dil modeline de `name`, `description` ve `inputs` ile bu bilgileri veriyoruz. Model `ping_host` isimli aracı çağırmak istediğinde `target` parametresine hangi değeri vereceğini de bize bildiriyor. Bu bilgilerle `forward` metodunu kütüphane çağırıyor.

İlk ajanımızı oluşturalım. Örneği kendi bilgisayarınızda bir model sunucusu kurmadan çalıştırabilmeniz için `ping` fonksiyonunun ve modelin döndüreceği cevapları kendimiz belirleyeceğiz.

```python
from unittest.mock import Mock
from smolagents import Model, ToolCallingAgent

ping = Mock(return_value={"sent": 3, "received": 2})
model = Model()

network = ToolCallingAgent(
    name="network_diagnostics",
    description="Check connectivity to a single host.",
    instructions="Use ping_host and report the number of replies.",
    tools=[PingHostTool(ping)],
    model=model,
)
```

Burada `description` ile `instructions` parametrelerine özellikle dikkat etmenizi istiyorum. `instructions` ile `network_diagnostics` ajanına ne yapması gerektiğini anlattık. Peki, bu ajanın ne iş yaptığını `description` ile kime anlatıyoruz?

## Bir ajan diğerini nasıl çağırıyor?

```python
coordinator = ToolCallingAgent(
    name="chat_coordinator",
    instructions="Delegate connectivity checks to network_diagnostics.",
    tools=[],
    managed_agents=[network],
    model=model,
)
```

İkinci ajanımızı oluştururken `tools` parametresine boş bir liste, `managed_agents` parametresine ise biraz önce oluşturduğumuz `network` nesnesini verdik. Bu sayede `chat_coordinator`, `network_diagnostics` isimli bir ajanı çağırabileceğini ve bu ajanın ne iş yaptığını öğrenmiş oldu. Dikkat ederseniz her ikisini de **aynı `model` nesnesini** kullanarak oluşturduk.

Şimdi modelin hangi sırayla, hangi cevapları döndürmesini istediğimizi yazalım. Aşağıdaki kodu önceki üç kod bloğunun devamına eklediğinizde örneği çalıştırabilirsiniz.

```python
import json
from smolagents.models import ChatMessage

def call(name, **args):
    message = json.dumps({"name": name, "arguments": args})
    return ChatMessage(role="assistant", content=message)

task = "192.0.2.10 adresine ping atar mısın?"
answer = "3 paketten 2 tanesine cevap geldi."
model.generate = Mock(side_effect=[
    call("network_diagnostics", task=task),  # (1)
    call("ping_host", target="192.0.2.10"),  # (2)
    call("final_answer", answer="2/3"),      # (3)
    call("final_answer", answer=answer),     # (4)
])

print(coordinator.run(task))
assert model.generate.call_count == 4
ping.assert_called_once_with("192.0.2.10")
```

Örneği çalıştırdığınızda `smolagents` adım çıktılarının ardından son satırda beklenen sonuç olarak şunu göreceksiniz:

```text
3 paketten 2 tanesine cevap geldi.
```

![Koordinatör görevi ağ ajanına devrediyor. Ağ ajanı ping_host sonucunu alıp koordinatöre dönüyor. En son koordinatör kullanıcıya cevap veriyor.](/assets/img/masal/ajan-cagrisi.svg)

*Numaralar `model.generate` metodunun çağrılma sırasını gösteriyor. Örnekteki paket sayıları da modelin cevapları da bize ait.*

1. `coordinator.run(task)` ile koordinatörü çalıştırdık. Modelden gelen ilk cevapta çağrılacak fonksiyonun adı olarak `network_diagnostics` verdik. `smolagents` bu isimle `managed_agents` içerisine eklediğimiz nesneyi bulup `network(task=task)` şeklinde çağırıyor. Python’da bir nesneyi bu şekilde çağırabilmemizi sağlayan `__call__` metodu, ağ ajanının `run` metodunu çalıştırıyor.
2. Bu sefer modelden cevap isteyen `network` nesnemiz. `ping_host` bu ajanın `tools` listesinde bulunduğundan `PingHostTool.forward` üzerinden `ping` fonksiyonumuz çağrılıyor.
3. Üçüncü çağrıda `network` ajanının modele gönderdiği mesajlar arasında `ping` fonksiyonumuzun geri döndürdüğü `{"sent": 3, "received": 2}` bilgisi de var. `final_answer` ile bu ajanın işini bitiriyoruz.
4. Koordinatör kaldığı yerden çalışmaya devam ediyor. Artık onun da elinde `network_diagnostics` ajanının verdiği `2/3` cevabı var. İkinci `final_answer` ile `coordinator.run(task)` çağrısından geri dönüyoruz.

`final_answer` çağrılarından birinin fazladan yazıldığını düşünmüş olabilirsiniz. Hangi `run` metodundan geri döndüğümüze baktığımızda her ikisine de neden ihtiyacımız olduğu anlaşılıyor.

Burada ufak bir hile yaptık. `ping` fonksiyonunun döndürdüğü `received` değerini 0 yapıp örneği tekrar çalıştırırsanız, ekrana yine 3 paketten 2 tanesine cevap geldiği yazılacak. Çünkü modelin cevaplarını da biz yazdık. Bu örnekle kontrol edebildiğimiz şey, verdiğimiz cevaplarla **hangi nesnenin hangi fonksiyonu çağırdığı**.

MASAL’da modeli oluştururken `OpenAIServerModel` sınıfından türettiğim `LocalToolModel` sınıfını kullanıyorum. Bu sayede *tool calling* destekleyen, OpenAI uyumlu bir API üzerinden yerel olarak çalıştırdığım dil modeline bağlanabiliyorum. İstersem her ajana farklı bir model de verebiliyorum.

## Koşullu istekler ve birden fazla adımı tek komutta yürütmek

Şimdi biraz önce yazdığımız ajandan bir isteğimiz daha olsun:

> Önce Proxmox API’sine erişip erişemediğini kontrol et. Eğer erişebiliyorsan sana verdiğim IP adresine ping at ve sonucu bana göster.

Bu işlemi yapan bir fonksiyon yazmamız sanırım birkaç dakikamızı alacaktır. Peki, yarın aynı koşul sağlandığında `ping` yerine `traceroute` çalıştırmak istersem ne yapacağız? Her iki fonksiyonu da zaten yazmışsam bunları hangi koşulda çağıracağımı uygulamayı kullanırken tek bir cümleyle söyleyemez miyim?

Gelin bu isteği **Agent Chat**’e gönderelim. Ekran kaydında gizlediğim yerel IP adresi yerine örnek bir adres kullandım.

```text
check if proxmox server is up and if its up ping 192.0.2.10
```

![Agent Chat’te birden fazla adım içeren bir isteğin tek model adımında network_diagnostics, check_service_health ve ping_host çağrılarıyla tamamlanması.](/assets/img/masal/kosullu-istek.gif)

*Proxmox API’sine erişebildiğimizi ve gönderdiğimiz üç pakete de cevap geldiğini görüyoruz. Ortalama süre 5,343 ms.*

Biraz önceki örnekte tek bir `ping` atabilmek için modelin `generate` metodunu dört kere çağırmıştık. Burada hem Proxmox sağlık kontrolünü hem de `ping` isteğini tek cümlede verdik. *Thinking* alanını açıp baktığımızda ise **bir** tane `Model` satırı ve üç tane `Tool request` görüyoruz. Üstelik ikinci ajanımızı çalıştırmamıza rağmen onun dil modeline hiç gitmedik.

`smolagents` bir ajanın diğerini çağırabilmesi için `task` parametresinin yanında bir de `additional_args` parametresi tanımlıyor. Yukarıdaki istek geldiğinde `chat_coordinator` ajanının `network_diagnostics` ajanına gönderdiği parametreler şu şekildedir:

```json
{
  "task": "check if proxmox server is up and if its up ping 192.0.2.10",
  "additional_args": {
    "requires_service": "proxmox",
    "operation": "ping_host",
    "target": "192.0.2.10"
  }
}
```

Peki, `chat_coordinator` modeli `additional_args` içinde tam olarak `requires_service`, `operation` ve `target` alanlarını üretmesi gerektiğini nereden bildi? Bunu iki yerden sağlıyorum:

1. `AgentFactory` içinde `network_diagnostics` nesnesinin `inputs["additional_args"]` şemasını, beklenen alanları tanımlayan `ConditionalCheck` Pydantic modelinin JSON şemasıyla güncelliyorum.
2. Koordinatörün sistem talimatında, Proxmox’a bağlı tek bir ağ kontrolü istendiğinde isteği bölmeden bu şemayla tek seferde devretmesini belirtiyorum.

Çalıştırmak istediğim fonksiyon, fonksiyonun parametresi ve hangi koşulda çağrılacağı artık belli. Bütün bu bilgileri tekrar bir dil modeline verip hangi fonksiyonu çağıracağımı sormama gerek var mı?

Biraz önce `network(task=task)` çağrısını yaptığımız yere geri dönelim. Bu çağrı sırasında kendi kodumu çalıştırabilmek için `ToolCallingAgent` sınıfından `MasalToolAgent` isimli bir sınıf türettim. Aşağıdaki ve bir sonraki kod bloğu, MASAL’ın gerçek kodundan sadeleştirilmiş öğretici kesitlerdir:

```python
from smolagents import ToolCallingAgent
from masal.agent_activity import delegated

class MasalToolAgent(ToolCallingAgent):
    def __call__(self, task: str, **kwargs):
        with delegated(self.name):
            return self._delegate(task, **kwargs)

    def _delegate(self, task, **kwargs):
        return super().__call__(task, **kwargs)
```

`delegated` ile hangi ajanın kimi çağırdığını takip ediyorum. `super().__call__` satırını doğrudan `with` bloğuna yazabilecekken neden bir de `_delegate` metodu ekledim? Bu sayede `NetworkDiagnosticsAgent` sınıfında sadece `_delegate` metodunu özelleştirebildim. Normal bir `ping` isteği geldiğinde `super()._delegate` ile biraz önce yazdığımız örnekteki gibi ajanı çalıştırabiliyorum. Koşullu bir istek geldiğinde ise `_conditional` metodunu çağırıyorum.

Etkileşimli bir istekte `additional_args` ile bir koşul gönderilmişse, `ConditionalCheck` ile parametreleri doğruluyorum. Şu an için koşul olarak Proxmox API’sine erişimi, yapılacak işlem olarak da `ping_host`, `dns_lookup`, `route_lookup` ve `trace_route` araçlarından bir tanesini kabul ediyorum. Örneğin model bunlara fazladan `"status": "connected"` gibi bir alan eklerse (`extra="forbid"`) isteği reddediyorum; servise erişip erişemediğimi Core kendisi kontrol ediyor.

Örneği basit tutmak adına sadece `ping_host` için, parametreleri doğruladıktan sonra yaptığımız işlemi yazalım:

```python
def check_then_ping(target, check_service_health, ping_host):
    health = check_service_health(service="proxmox")
    if health["status"] != "connected":
        return "skipped"
    return ping_host(target=target)["status"]
```

Aynı hedefe başka bir ajan üzerinden doğrudan `ping_host` çağrıldığında da izin sınırlarının korunması için, hedef adresin **Settings → Network diagnostics** ekranında izinli olup olmadığını `check_then_ping` içinde değil doğrudan ağ aracının içinde denetliyorum. Envanterimde bir makinenin kayıtlı olması, ona her bağlamda aktif paket göndermeye izin verdiğim anlamına gelmiyor.

Gelin koşulun sağlanmadığı durumda `ping_host` aracının hiç çağrılmadığını, koşul sağlandığında ise sırayla çalıştığını test edelim:

```python
from unittest.mock import Mock

target = "192.0.2.10"
health = Mock(return_value={"status": "timeout"})
ping_host = Mock(return_value={"status": "ok"})

assert check_then_ping(target, health, ping_host) == "skipped"
ping_host.assert_not_called()

health.return_value = {"status": "connected"}
assert check_then_ping(target, health, ping_host) == "ok"
ping_host.assert_called_once_with(target=target)
```

İlk durumda API’den cevap alamadık; Proxmox’un kesin olarak kapalı olduğunu söyleyemesek de `ping_host` aracını **hiç çağırmadığımızı** doğruluyoruz. İkinci durumda ise önce Proxmox sağlık kontrolü geçiyor, ardından `ping_host` beklenen hedefle bir kez çağrılıyor.

Burada geriye küçük ama önemli bir soru kalıyor: Koşullu işlemi ağ ajanı içinde model çalıştırmadan tamamladık, peki `chat_coordinator` sonucu aldıktan sonra neden tekrar kendi dil modeline dönmedi? Bunun için Core’un ürettiği yanıtı `FinalToolAnswer` isimli `str` alt sınıfıyla sarıyorum. `MasalToolAgent.process_tool_calls` metodu, dönen araç çıktısı bu türdense `smolagents`’in beklediği `is_final_answer` bayrağını `True` olarak işaretliyor:

```python
class FinalToolAnswer(str):
    """A complete Core reply that needs no further model step."""

# MasalToolAgent.process_tool_calls içinde:
if isinstance(item, ToolOutput) and isinstance(item.output, FinalToolAnswer):
    item.output = str(item.output)
    item.is_final_answer = True
```

Bu sayede ağ ajanını çalıştırıp birden fazla aracı sırayla işletmiş olmamıza rağmen, yukarıdaki örnekte modele **sadece bir kere** istek göndermiş olduk.

`ping` yerine `traceroute` çalıştırmak istersem koordinatörün göndereceği `operation` değerinin `trace_route` olması yeterli. Her iki durumda da paketleri MASAL Core’un çalıştığı makinenin gönderdiğini unutmayın. Terminali açtığım bilgisayarın yönlendirme tablosu farklıysa aynı IP adresine kendi bilgisayarımdan yaptığım `traceroute` ile farklı bir sonuç alabilirim.

## Etkileşimli sohbetten otonom L8 incelemesine

Şimdi ilk örneğimizdeki `coordinator` nesnesini bir kenara bırakalım. `network` nesnemizi bir başka `ToolCallingAgent`’ın `managed_agents` listesine eklememize engel olan bir şey var mı?

![Operatör Chat Coordinator’a, seçilmiş L1 alarmları Triage Agent’a ulaşıyor. Her ikisi de Investigation Master’ı çağırabiliyor. Ağ ajanının araçları kendisini çağıran ajana göre değişiyor.](/assets/img/masal/ajan-mimarisi.svg)

*MASAL’da kullandığım ajanlar ve araçlarından bir kısmı. Oklar hangi ajanın kimi çağırabildiğini gösteriyor. Kesik çizgilerle gösterdiğim bağlantılar henüz birer fikir.*

Örneğin Gitea runner’ın çalıştığı Ubuntu sanal makinesinden yapılan bir bağlantının Suricata’da bir alarma sebep olduğunu düşünelim. L1’de belirlediğim kurallara göre bu alarmı `triage_agent` inceleyebilir. Daha detaylı bir incelemeye ihtiyaç duyarsa `investigation_master` ajanını çağırabiliyor. **Monitor** ekranından aynı kaydı seçip `i` tuşuna bastığımda da incelemeyi kendim başlatabiliyorum. Bu aşamaya **L8** adını verdim.

`investigation_master` ilgili bağlantının paketlerine ihtiyaç duyarsa `zeek_analyst` ajanına `additional_args` ile `case_id` ve `event_id` bilgilerini verebiliyor. Bu iki bilgiyi aldığımda biraz önce Proxmox örneğinde yaptığımız işlemin bir benzerini yapıyorum. Önce `fetch_event_pcap` ile paketleri almaya çalışıyorum. Paketleri alabildiysem `run_zeek_analysis` aracına kaydettiğim dosyaya ait `artifact_id` değerini veriyorum. Paketlere ulaşamamışsam Zeek’i hiç çalıştırmadan nedenini `investigation_master`’a bildiriyorum.

Peki, `investigation_master` aynı zamanda bir IP adresine erişip erişemediğimizi kontrol etmek isterse? Bunun için de `network_diagnostics` ajanımızı kullanabiliriz. Ancak bu ajan, iki tane Ubuntu Server bulduğunda hangisini kastettiğimi sormak isterse gece yarısı kime soracak?

`AgentFactory` içerisinde aynı sınıftan iki ayrı nesne oluşturuyorum. `chat_coordinator` için oluşturduğum nesne, `lookup_network` ile envantere bakabiliyor, `user_input` ile bana soru sorabiliyor ve `check_service_health` ile Proxmox API’sini kontrol edebiliyor. `investigation_master` için oluşturduğum nesneye bu üç aracı vermiyorum. Üstelik kontrol edebileceği IP adreslerini de incelemekte olduğu olayın kayıtlarında yer alan ve erişimine izin verdiğim adreslerle sınırlandırıyorum.

![Agents ekranında chat_coordinator, triage_agent, investigation_master, zeek_analyst ve network_diagnostics rollerine göre değişen araçlar.](/assets/img/masal/ajanlar.gif)

***Agents** ekranındaki “Can delegate to” alanına ve `network_diagnostics` için listelenen araçlara dikkat edin. Bu örnekte farklı görevler için aynı yerel modeli kullandım.*

Ajanlar çalışırken kimin kimi çağırdığını yine **Agents** sekmesinin altındaki **Calls** tablosundan canlı izleyebiliyorum. Aşağıdaki ekran görüntüsünde `chat_coordinator` ve `investigation_master` aynı anda çalışırken `Recent` listesinde bir önceki `network_diagnostics → ping_host` ve `L8 → investigation_master` çağrıları da görünüyor.

![Agents sekmesinde chat_coordinator ve investigation_master aynı anda çalışırken Live ve Recent çağrı geçmişi.](/assets/img/masal/ajanlar-canli.png)

***Agents** ekranının canlı çağrı görünümü: `chat_coordinator` inceleme ajanına görev devrederken daha önceki `ping_host` ve L8 çağrıları da süre ve son araç bilgisiyle listeleniyor.*

Şekilde `chat_coordinator`’a bağlı bir de `python_executor` göreceksiniz. Bu aracı açmışsam örneğin son sorgumun sonucu üzerinde bir Python kodu çalıştırmasını isteyebiliyorum. Kodu ve üzerinde çalışacağı veriyi görüp onayladıktan sonra kod izole bir container içerisinde çalışıyor.

İleride gece oluşan alarmları her sabah bana raporlayan bir ajan yazmak istediğimi varsayalım. Bu ajanı oluştururken `managed_agents` listesine `investigation_master` ve `network_diagnostics` ajanlarını ekleyebilirim. Şekildeki *Future Master Agent* ile göstermek istediğim de bu.

Hangi incelemelerin otomatik olarak başlatılacağını çalışma anında değiştirebiliyorum. Örneğin aşağıdaki komutla L1 için `smart` politikasını (P1 alarmlarını her zaman, P2’lerde ise Spamhaus/DROP benzeri gelen tarama gürültüsünü eleyerek incelemeye alan kural) seçip L2 ve L3’ün yeni P2 bulguları için otomatik incelemeyi açıyorum:

```bash
python -m masal policy smart --cooldown 900 --l2 --l3
```

İncelemeleri tekrar kendim başlatmak istersem aşağıdaki komutu kullanıyorum. Her iki durumda da ağ trafiğini izlemeye devam ediyorum. Bu ayarlar Core yeniden başlatılana kadar geçerli.

```bash
python -m masal policy off --no-l2 --no-l3
```

## Müdahale önerileri ve operatör onayı

Otomatik inceleme alabildiğimize göre sıradaki soru şu: uygulama kendi kendine bir IP adresini engelleyebilir mi? Cevap vermeden önce küçük bir örnek vermek istiyorum. Saat 10.00’da telefonuma verilmiş bir IP adresinin, saat 14.00’te başka bir cihaza verildiğini varsayalım. Ben akşam eve geldiğimde sabahki alarmı açıp o an envanterde gördüğüm cihazı engellersem ne olacak?

Bu sebeple bir kaydı bir cihazla ilişkilendirirken IP adresinin **olayın gerçekleştiği anda** hangi cihaza ait olduğunu bilmem gerekiyor. L2 veya L3’ün ürettiği bir bulgu için bu bilgiyi doğrulayamadığımda `ip_reviewer` ilgili IP’nin trafiğini inceleyebiliyor. Ancak bu ajan cihazın ağdan izole edilmesini öneremiyor.

Cihazı doğrulayabildiğimizi ve bir müdahale önerisi oluştuğunu varsayalım. Bugünkü uygulamada bu öneriyi **Actions** ekranında benim onaylamam gerekiyor. Örneğin Proxmox üzerindeki ilgili sanal makinenin firewall kuralında kullandığım IPSet’e bir adres ekleyebiliyorum. Cloudflare üzerinden yayınladığım bir web servisi içinse ilgili WAF kuralının kullandığı IP listesini güncelleyebiliyorum. İkinci işlem, WireGuard üzerinden ev ağıma gelen trafiği engellemeyecektir.

Engelleme işlemi için bir süre de belirleyebiliyorum. Bu süre dolduğunda MASAL, eklediği kaydın hâlâ kendi kontrolünde olduğunu doğrulayabilirse işlemi geri alıyor. Arada ben gidip aynı kaydı değiştirdiysem, bu sefer kaydı silmeden önce tekrar incelememi istiyor.

IPSet’i tekrar okuyarak adresin listeye eklendiğini kontrol etmek oldukça kolay. İlgili firewall kuralının doğru sırada olduğunu ve paketin gerçekten engellendiğini söyleyebilmek için ise trafiği tekrar kontrol etmem gerekiyor. Sanırım bir ağ izleme uygulaması yazmaya başlayıp sonunda tekrar paketleri izlemeye dönmemiz de oldukça doğal.

## MASAL’a MCP üzerinden salt okunur erişim

Şimdi de **Agent Chat**’e sorduğum bir başka soruya bakalım:

```text
how many alerts do we have and what are the severities?
```

![Agent Chat’in son 24 saatteki 1235 alarmı önem derecelerine göre grupladığı ve en sık görülen imzaları listelediği cevap.](/assets/img/masal/alarmlar.png)

*Soruda herhangi bir zaman aralığı belirtmedim. Cevapta son 24 saatin kullanıldığını görebiliyoruz.*

`chat_coordinator` bu soruyu kendi araçlarından `get_alert_summary` ile cevaplayabiliyor. Ekrandaki iki sayıyı topladığımız zaman 1089 + 146 = 1235 sonucunu elde ediyoruz. Peki, `3s (High)` ifadesindeki `High` nereden geldi?

`get_alert_summary` şu an `alert.severity` değerini olduğu gibi alıp her bir sayı için alarm toplamını döndürüyor; `High` ifadesini döndürdüğüm bir yer yok. [Suricata’nın kaynak koduna](https://github.com/OISF/suricata/blob/main/src/output-json-alert.c) baktığımızda `severity` alanına kuralın önceliğinin yazıldığını görüyoruz. [En yüksek öncelik 1](https://docs.suricata.io/en/latest/rules/meta.html#priority) olduğuna göre modelin 3’e 2’den daha yüksek bir öncelik vermesi hatalı. Bu eşlemeyi her soru sorduğumda dil modeline tekrar yaptırmaktansa doğrudan `get_alert_summary` içinde bir kere yazıp test etmek sonraki temizlik işlerimden biri olacak.

Hatta kod yazarken kullandığım uygulamadan ayrılmadan, doğrudan `get_alert_summary` aracının sonucuna erişebilsem oldukça güzel olmaz mıydı?

![Planlanan MCP bağlantısında Codex, Claude Code ve OpenCode yerel MCP sunucusu üzerinden Core’a erişiyor. Agent Chat, EveBox sorguları ve yerel GeoIP ile ASN sorguları farklı yollar izliyor.](/assets/img/masal/mcp.svg)

*MASAL için planladığım MCP desteği. Henüz bu bağlantı üzerinden sorgu yapamıyorum.*

Bunun için Codex, Claude Code veya OpenCode’un başlatacağı bir [Model Context Protocol (MCP) sunucusu](https://modelcontextprotocol.io/specification/latest/basic/transports) yazmayı planlıyorum. İstemci bu uygulamayla `stdio` üzerinden haberleşecek. MCP sunucusu da TUI ve CLI’da yaptığım gibi çalışmakta olan MASAL Core’a bağlanacak.

Örneğin “Son bir saatte kaç alarm oluştu?” diye sorduğumda `masal_alerts` ile doğrudan sorgu yapabilmek istiyorum. “Peki, reverse proxy’ye gelen istekler nereden gelmiş?” diye sorduğumda da `masal_inbound_events` ile Nginx’in hedef olduğu olayları bulup kaynak IP adreslerini yerel bir veritabanından ülke ve otonom sistem numarası (ASN) bilgileriyle eşleştirebilirim. Burada da homelab’in nasıl kurulduğunu biliyor olmamız işimize yarayacak. Örneğin Cloudflare üzerinden gelen bir istekte sensörümün gördüğü adres Cloudflare’a ait olabilir.

Her iki sorguyu da MASAL’ın kullandığı yerel dil modeli kapalıyken yapabilmek istiyorum. Konuşmanın devamında bir ajanın yardımına ihtiyacım olduğunda ise `masal_chat` üzerinden **Agent Chat**’e ulaşabilirim. İlk etapta MCP üzerinden sadece okuma işlemlerine izin vermeyi planlıyorum. Örneğin bir ajan başka bir ajanı çağırsa bile bu yolla `ping` atamayacak veya bir IP adresinin engellenmesini öneremeyecek.

## Yol haritası: L5 ve L7 katmanları

Yazının başındaki çizime dikkat ettiyseniz L3’ten sonra L8’e geçtiğimi görmüşsünüzdür. Arada kalan katmanları henüz geliştirmedim. Yol haritamda saatlik korelasyon (L4) ve günlük özet raporu (L6) katmanları da yer alıyor; ancak burada uzun dönemli davranış örneği olarak **L5** ve **L7**’yi yine televizyon üzerinden anlatmak istiyorum.

Televizyonumuzun gün içerisinde internet üzerindeki bir adrese toplam 2880 KB veri gönderdiğini düşünelim. Sanırım sadece bu rakama baksam pek de ilgimi çekmezdi. Gelin bir de bu veriyi ne zaman gönderdiğine bakalım.

![L5 örneğinde televizyonun aynı adrese gönderdiği 10 KB’lık veriler arasında 300, 301 ve 299 saniye var. L7 örneğinde haftalık toplam altı haftada 8 MB’tan 20,16 MB’a çıkıyor.](/assets/img/masal/l5-l7.svg)

*Her iki grafikte de aynı televizyonun aynı adrese gönderdiği veriye bakıyoruz. Rakamları örnek olarak verdim.*

İlk dört bağlantının saatlerine baktığımız zaman televizyonumuzun yaklaşık beş dakikada bir 10 KB veri gönderdiğini görüyoruz. Saatte 12 kez, gün boyunca bu şekilde devam ederse `12 × 24 × 10 = 2880 KB`, bir haftada ise 20,16 MB veri göndermiş olacak. Benim asıl merak ettiğim, bu bağlantıların neden beşer dakika arayla yapıldığı ve televizyonun ne zamandır bu adresle haberleştiği.

**L5 – Threat Hunting** katmanında altı saatte bir son 24 saatin kayıtlarını önceki 30 günle karşılaştırmayı planlıyorum. Yukarıdaki gibi düzenli aralıklarla tekrarlanan bağlantıları (*beaconing*), uzun süre boyunca azar azar dışarıya veri gönderilmesini ve birden fazla cihazın aynı yeni adrese bağlanmaya başlamasını araştırmak istiyorum.

Peki, televizyon her beş dakikada bir yazılım güncellemesi olup olmadığını kontrol ediyorsa? Sanırım böyle bir durumda her altı saatte bir aynı uyarıyı almak istemezdim.

**L7 – Uzun vadeli analiz** katmanında ise haftada bir son yedi günü, elimde biriken 30–90 günlük verilerle karşılaştırmak istiyorum. İkinci grafiğe baktığımızda televizyonun aynı adrese gönderdiği veri miktarının her hafta biraz daha arttığını görüyoruz. İlk hafta 8 MB olan veri miktarı altıncı haftada iki katından fazlasına çıkmış.

Bir de daha önce engellediğim IP adreslerinden hangilerinin hâlâ listede olduğunu kontrol etmek ve sürekli yanlış alarm üreten kuralları tespit etmek istiyorum. L7 bu kurallarla ilgili bana değişiklik önerebilecek. Kuralı değiştirip değiştirmeye yine ben karar vereceğim.

## Policy Engine, bildirim ve süreli veto

Yukarıda `python -m masal policy` komutuyla hangi olayların otomatik olarak inceleneceğini belirlemiştik. Geliştirmeyi planladığım *Policy Engine* ile inceleme sonucunda **hangi durumda, hangi cihaza, ne kadar süreyle müdahale edilebileceğini** de tanımlamak istiyorum.

Gelin simülasyon için hazırladığım `pol-tv` isimli örnek kurala bakalım. Risk puanının en az 80 olması, trafiğin gerçekten o televizyona ait olduğunun doğrulanması ve Zeek raporunun bulunması gerekiyor. Ayrıca ilgili cihaz veya cihaz grubu için bu işleme açıkça izin vermiş olmam (`response_grant`) gerekiyor.

Bu kuralı yayınlamadan önce örneğin bir hafta boyunca `dry-run` modunda çalıştırmak istiyorum. Böylece televizyonun internet erişimine hiç dokunmadan “Bu kuralı kullanıyor olsaydım bir haftada kaç kere televizyonun internetini kesecektim?” sorusunun cevabını alabilirim.

Kuralı yayınladıktan sonra koşullar sağlandığında Telegram, Discord veya bir webhook üzerinden aşağıdakine benzer bir bildirim almak istiyorum:

> Televizyonun internet erişimi 30 dakika süreyle kısıtlanacak. İşlemi iptal etmek için 60 saniyeniz var.

Yukarıda “Onaylamak için 60 saniyeniz var” yazmış olsaydım, ben uyurken televizyonun internet erişimine ne olacaktı? Onayımı bekleyen bir işlemde cevap vermediğim sürece televizyon internete çıkmaya devam edecekti. Örnekteki kuralda ise `timeout_authorized` seçeneğini kullandım. Bildirim başarıyla gönderildikten sonra 60 saniye içerisinde işlemi veto etmezsem kısıtlama uygulanabilecek.

![Planlanan pol-tv kuralında bildirim gönderilemezse, 60 saniye içinde veto edersem veya koşullar artık sağlanmıyorsa internet erişimi kısıtlanmıyor. Diğer durumda kısıtlama 30 dakika sürüyor.](/assets/img/masal/bildirim-ve-veto.svg)

*Bildirim gönderilemezse televizyonun internet erişimine dokunulmayacak.*

Yukarıdaki şekilde en son yaptığımız kontrol dikkatinizi çekmiş olabilir. Bildirimi göndermeden önce zaten bütün koşulları kontrol etmiştik. Peki, ben bu 60 saniye içerisinde gidip televizyon için verdiğim müdahale yetkisini kaldırırsam ne olacak? İşlemi gerçekleştirmeden hemen önce aynı kontrolleri bir kere daha yapmamız gerekiyor.

## MASAL’ı tam otonom çalıştırmak

Son aşamada MASAL’ı üç farklı modda çalıştırabilmek istiyorum. Aynı olayın gece saat üçte meydana geldiğini ve benim de uyuduğumu varsayalım. Sabah kalktığımda her birinde ne göreceğime bakalım.

| Çalışma modu | Sabah kalktığımda ne göreceğim?                                                                                                                |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `manual`     | MASAL’ın kaydettiği bulguyu göreceğim. İncelemeyi kendim başlatacağım.                                                                         |
| `supervised` | Otomatik incelemeye aldığım vakanın sonucunu ve onayımı bekleyen öneriyi göreceğim. Süreli veto tanımladıysam yukarıdaki kural geçerli olacak. |
| `autonomous` | Önceden yetki verdiğim bir müdahale için ne yapıldığını, işe yarayıp yaramadığını ve işlemin geri alınıp alınmadığını görebileceğim.           |

Tam otonom moda geçtiğimde yukarıdaki 60 saniyelik bekleme süresini sıfıra indirsem yeterli olur mu? O kuralı yazarken müdahale edebilmek için kendime 60 saniye ayırmıştım. Çalışma modunu değiştirdiğimde de bu hakkımı kaybetmek istemiyorum.

Bu sebeple, her seferinde onayımı beklemeden yapılabilecek işlemler için ayrıca **ön yetki** vermeyi planlıyorum. Hangi cihazda, hangi sağlayıcı üzerinden, ne kadar süreyle ve hangi koşullarda işlem yapılabileceğini önceden belirleyeceğim. Core’un cihaz kimliğini, kanıtların güncelliğini ve verdiğim yetkinin hâlâ geçerli olup olmadığını işlemi uygulamadan hemen önce tekrar kontrol etmesini istiyorum. Bir ajanın olaya 100 üzerinden 100 risk puanı vermesi ona bu yetkiyi kazandırmayacak.

![Manuel modda incelemeyi ben başlatıyorum. Gözetimli modda onay kuralı, tam otonom modda ön yetki kontrol ediliyor. Örnekte televizyonun internete veri göndermesi dururken yerel Jellyfin bağlantısı devam ediyor.](/assets/img/masal/otonom-mod.svg)

*Televizyonun internet erişimini yarım saatliğine kısıtladığımızı varsayalım. Bu işlemin başarılı olup olmadığını nasıl kontrol edebiliriz?*

İlk olarak televizyonun ilgili adrese veri göndermeyi bırakıp bırakmadığına bakabiliriz. Peki, ben hâlâ ev ağımdaki Jellyfin sunucusundan film izleyebiliyor muyum? Televizyonun bütün ağ bağlantısını kesmişsem ilk kontrolü başarıyla geçmiş olacağım. İkinci kontrolü neden yapmak istediğimi sanırım tahmin edebilirsiniz.

MASAL’ın işlemin etkisini kontrol etmesini, süre dolduğunda veya belirlediğim koşul gerçekleştiğinde kendi yaptığı değişikliği geri alıp sonucu raporlamasını istiyorum. Sonuçtan emin olamıyorsa aynı işlemi tekrar tekrar denemeden durup bana haber vermeli. Dilediğim zaman da tek bir vakanın, bir cihazın ya da bütün sistemin kontrolünü devralabilmeliyim.

## Sunucu içindeki kör nokta: `masal-edge-agent`

Yazının başında Ubuntu sanal makinemin bir saat içinde internetten birkaç GB veri indirdiğinden bahsetmiştim. Raspberry Pi üzerindeki Suricata, bu trafiğin Ubuntu VM’nin IP adresinden çıktığını, hangi dış adrese ve porta gittiğini görebiliyor. Ancak burada ağ izlemenin doğal bir sınırı var: **Ağ görünürlüğü (*network visibility*) hangi makinenin kiminle konuştuğunu söyler; o bağlantıyı makine içinde hangi programın, hangi kullanıcıyla ve hangi Docker container’ından açtığını söylemez.** Çünkü bu bilgiler ağ paketlerinde değil, işletim sisteminin ve Linux çekirdeğinin içindedir.

Bu eksikliği **uç nokta görünürlüğü (*endpoint visibility*)** ile kapatmak için ayrı bir proje olarak **`masal-edge-agent`** servisini geliştirmeyi planlıyorum. İlk bakışta bu iş için saatlik süreç veya port taraması yapan hazır bir envanter aracı yeterli gibi görünebilir. Fakat kısa ömürlü bir süreç yalnızca birkaç saniyeliğine çalışıp dışarıya bir TCP bağlantısı açıp kapandığında, iki tarama arasında tamamen görünmez kalır. Her Docker container’ının içine ayrı bir izleme aracı kurmak da yönetmek istediğim bir yük değil.

Bu yüzden `masal-edge-agent`’ı doğrudan Ubuntu Server VM üzerinde çalışan bağımsız bir C++20 ve SQLite servisi olarak tasarladım. İlk canlı sürümde süreç çalıştırma ve dışarı yönlü TCP bağlantı girişimlerini yerel **Tetragon** akışından (ileride ölçüm sonuçlarına göre gerekirse doğrudan `libbpf` üzerinden) almayı hedefliyorum. Servis; komut satırı argümanlarını, token’ları veya paket içeriklerini toplamadan yalnızca izin verilen süreç, kullanıcı ve soket alanlarını yerel SQLite veritabanına yazacak. Böylece Core, LLM veya internet erişimi olmasa bile yerel CLI üzerinden şu soruya doğrudan cevap alabileceğim:

> Dün gece 02.00 ile 02.15 arasında bu sunucudan belirli bir IP adresine hangi program, hangi kullanıcı kimliğiyle TCP bağlantısı açmayı denedi?

İlk aşamada (`v0.1`) süreç ve TCP girişimi kayıtlarını yerel sorgulama ve canlı izleme için açmayı, ikinci adımda (`v0.2`) ise cgroup, PID namespace ve Linux Conntrack eşleştirmesiyle bağlantıyı doğrudan ilgili Docker container’ına bağlamayı planlıyorum. Sonrasında isteğe bağlı bir aktarıcıyla bu olayları MASAL Core’a da taşıyabilirim; böylece bir ajan ağdaki alışılmadık çıkışı incelerken o bağlantının sunucu içinde gerçekten hangi süreçten çıktığını da kanıt olarak görebilecek.

## Varmak istediğim nihai mimari

Buraya kadar anlattığım bütün parçaları yan yana koyduğumuzda ulaşmak istediğim büyük resim aşağıdaki gibi şekilleniyor.

![İnternet, Router ve Firewall, Managed Switch, Proxmox üzerindeki servisler, doğrudan izlenen VM ve edge uç noktalarındaki masal-edge-agent, Raspberry Pi 5 sensörü, MASAL Core ve bağımsız Raspberry Pi 4 sağlık kontrolünü gösteren nihai mimari.](/assets/img/masal/nihai-mimari.svg)

*Nihai mimaride ağ görünürlüğü, sunucu günlükleri, uç nokta verileri ve dış sağlık kontrolleri birbirinden ayrılıyor.*

Bu yapıda `masal-edge-agent` ayrı bir güvenlik VM’inde değil, çekirdek olaylarını doğrudan gözleyebilmesi için **`Ubuntu Application VM`** üzerinde (ve ileride süreç düzeyinde izlemek istediğim diğer Linux VM ya da *edge* makinelerde) yerel servis olarak çalışıyor. Böylece `Proxmox`, `Nginx LXC` ve `Ubuntu Application VM` günlükleri **Merkezi Log Yönetimi** üzerinden, her makinedeki `masal-edge-agent` uç nokta olayları ile Raspberry Pi 5’teki `EveBox` ve `Offline Zeek` kanıtları ise doğrudan `MASAL Core`’da birleşiyor. Core da bu birleşik bağlamla yerel dil modelini (**Local LLM**), operatör arayüzünü (**MASAL Console**) ve müdahale katmanını (**Response Service**) besliyor.

Şemanın sol altındaki **Raspberry Pi 4** ise ayrı bir fiziksel cihaz olarak `MASAL Core`, `Proxmox` ve `Raspberry Pi 5` üzerinde dışarıdan sağlık kontrolü (*Health Check*) yapıyor; böylece ana mini PC’de veya sensörde bir sorun çıktığında sistemin kendi kendini izleyememe riskini ortadan kaldırmak istiyorum.

## Peki, televizyonun Gitea ile ne işi varmış?

Yazının başındaki örneğe geri dönelim. Televizyonun Gitea’ya bağlanmaya çalıştığını gördük. Peki, bağlantı kurulabilmiş mi? Aralarında herhangi bir veri alışverişi olmuş mu? Televizyon o gece başka hangi cihazlara bağlanmaya çalışmış? Aynı şeyi geçen hafta da yapmış mı?

Tek başına bu bağlantıya bakarak televizyonumun hacklendiğini söyleyemem. Ancak EveBox’ı açtığımda benim de ilk etapta bakacağım şeyler bunlar. MASAL’ı geliştirirken istediğim de bu incelemenin gece saat üçte, paketler henüz silinmemişken yapılabilmesiydi. Böylece sabah kalktığımda hangi IP adresini sorgulamam gerektiğini de sanırım öğrenmiş olurum.

Yazı boyunca mevcut çalışan parçalarla yol haritasını birlikte anlattım; bugünkü durumu kısaca ayırmak gerekirse:

| Durum               | Bileşenler                                                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Şu an çalışıyor** | L0–L3 izleme katmanları, L8 (`triage_agent`, `investigation_master`, `zeek_analyst`, `network_diagnostics`), **Agent Chat**, **TUI/CLI** ve onaylı Proxmox/Cloudflare müdahalesi |
| **Yol haritasında** | Salt okunur MCP sunucusu, L4–L7 katmanları, *Policy Engine*, bildirim/veto, tam otonom mod ve **`masal-edge-agent`**                                                             |

Gelelim Ubuntu sanal makinemin indirdiği birkaç GB veriye. Bu veriyi Gitea runner mı indirmişti? Elimde sadece Ubuntu’nun IP adresi varsa kaç tane ajan çalıştırırsam çalıştırayım bu soruya cevap veremeyeceğim. Bunun için hem `masal-edge-agent` gibi sunucu içi süreç kanıtına hem de runner’ın o saatte hangi işi çalıştırdığına ve bu işin loglarına bakmam gerekiyor.

Gitea’dan belirli bir saat aralığında çalışan işleri getiren bir fonksiyon yazdığımı düşünelim. `PingHostTool` örneğinde yaptığımız gibi bu fonksiyonu bir `Tool` içerisine alıp `investigation_master` ajanının `tools` listesine ekleyebilirim. Peki, ileride bir de build loglarını inceleyen bir ajan yazarsam?

Sanırım onu hangi listeye ekleyeceğimi artık biliyorsunuz. :)
