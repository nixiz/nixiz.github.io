---
layout: post
title: C++ 20 ile Gelen Yenilikler - Part III
subtitle: C++ 20 Coroutines
thumbnail-img: /assets/img/cpp20-timeline.png
share-img: /assets/img/cpp20-timeline.png
nav-short: true
comments: true
readtime: true
show-avatar: false
language: tr
tags: [C++, C++20, yazılım, coroutines]
---

![C++ standartlarının zaman çizelgesi](/assets/img/cpp20-timeline.png){: .mx-auto.d-block :}

## Bir bağlantı kurulurken program nerede bekliyor?

Bir TCP sunucusuna bağlanıp bize gönderdiği ilk birkaç baytı geri yazmak istediğimizi düşünelim. Yapacağımız işler sırayla belli. Önce bağlantı kurulacak, sonra socket üzerinden veri okuyacağız, en sonunda da okuduğumuz kadarını geri yazacağız. Bağlantı kurulurken aynı thread üzerinde başka bir socket'e gelen veriyi de işlemek istiyorsak, bu üç adımı kodda nasıl yan yana tutabiliriz?

Boost.Asio ile yazılmış bir istemciden küçük bir parça alalım. Burada `socket`, bir `tcp::socket` nesnesi, `peer` ise bağlanmak istediğimiz adres ve port. Bağlantı tamamlandığında ne yapacağımızı bir callback ile belirtebiliriz.

```cpp
socket.async_connect(peer, [](boost::system::error_code error) {
    if (error) {
        std::cerr << error.message() << '\n';
        return;
    }
    std::cout << "Bağlantı kuruldu\n";
    // İlk okumayı burada başlatabiliriz.
});
io.run();
```

`async_connect` isteği başlatıp geri döner. Bu örnekte `io.run()` çağrısını yapan thread, bağlantının sonucunu bildiren callback'i ve o sırada hazır olan diğer işleri çalıştırır. Bir sonraki adımda okuma başlatırsak, kaç bayt okuduğumuzu da o işlemin callback'inde öğreniriz. İşlemler arasındaki bağı artık callback'ler taşıyor. Örneğin okuma için verdiğimiz tamponun, okuma tamamlanana kadar yaşamasını sağlamak bize düşüyor.

Aynı bağlantının sonucunu bir `std::future<void>` üzerinden de alabiliriz. Aynı istemcide callback'in yerine `use_future` verelim.

```cpp
auto connected = socket.async_connect(peer, boost::asio::use_future);
// Bağlantının sonucuna ihtiyaç duymayan işleri burada yapabiliriz.
io.run();
connected.get();
```

`get()`, sonuç hazırsa hemen döner ve bağlantı hatası varsa exception fırlatır. Sonuç henüz hazır değilse çağıran thread'i bekletir. Örneğimizde tek thread var ve tamamlanma bildirimini de o işleyecek. Bu yüzden `get()` çağrısını `run()` sonrasına koyduk. Peki bağlantıyı başlattığımız fonksiyonda bir sonraki satıra “şimdi oku” yazabilsek ve bağlantı tamamlanana kadar thread diğer socket'lerle ilgilenebilse? C++20 ile gelen coroutine'lerin bu akışı nasıl kurduğuna, önce ağ bağlantısına ihtiyaç duymayan bir örnekle bakalım.

## Bir fonksiyon kaldığı yerden nasıl devam eder?

```cpp
int get_zero()
{
    return 0;
}

int main()
{
    return get_zero();
}
```

`main`, `get_zero()` çağrısının sonucunu aldığında `get_zero` içindeki iş bitmiştir. Aynı fonksiyonu tekrar çağırırsak gövdesine baştan gireriz. Aşağıdaki şekilde kontrolün çağıran fonksiyona döndüğü tek bir nokta görüyoruz.

![Normal fonksiyon çağrısında kontrol, alt rutin bitince çağırana döner.](/assets/img/func-routine.PNG)

Bir coroutine'de ise kontrolü çağırana geri verdiğimiz anda fonksiyonun işi hâlâ sürüyor olabilir. Şekildeki *Suspend* okunu izleyelim. Coroutine o noktada duraklıyor. Daha sonra onu devam ettiren kod (*Resumer*), aynı çağrının kaldığı yerden çalışmasını sağlıyor. Arada değeri gerekecek yerel değişkenler de yaşamaya devam ediyor.

![Coroutine durakladığında kontrol çağırana geçer. Resume aynı çağrıyı kaldığı yerden sürdürür.](/assets/img/func-coroutine.PNG)

Bütün bunları tek thread üzerinde deneyebiliriz. Örneğin bir `for` döngüsü önce üreticiden bir sayı istesin, sonra bu sayıyı ekrana yazsın. O sırada üreticinin bir sonraki sayıyı hesaplamak için beklemesi yeterli. C++20'nin bize kazandırdığı, bir sonraki adımı ve oraya kadar saklanacak değişkenleri elle bir sınıfa taşıma işini derleyiciye bırakabilmemiz.

## `co_yield` ile sayıları birer birer üretelim

Ranges yazısında `std::views::iota(1) | std::views::take(9)` ile 1'den başlayıp dokuz sayı almıştık. Şimdi başlangıcı ve istediğimiz eleman sayısını parametre olarak alan bir `iota` yazalım. Dönüşte kullanacağımız `generator<int>`, birazdan geliştireceğimiz sınıf. C++20 bize `<coroutine>` başlığındaki temel tipleri veriyor. Hazır `std::generator` ise C++23 ile standart kütüphaneye girdi. [Önceki Ranges örneği]({% post_url 2020-12-17-cpp20-ranges %}) · [C++23 range generators](https://timsong-cpp.github.io/cppwp/n4950/coro.generator)

```cpp
generator<int> iota(int first, int count)
{
    for (int offset = 0; offset < count; ++offset) {
        co_yield first + offset;
    }
    co_return;
}
```

`iota(10, 3)` çağrısını `for (int n : iota(10, 3))` şeklinde dolaştığımızı düşünelim. İlk adımda `offset` sıfır. `co_yield` ile 10 değerini döngüye sunuyoruz ve burada duraklıyoruz. Döngü 10'u kullanırken üretici henüz `++offset` satırına gelmedi. Bir sonraki eleman istendiğinde tam oradan devam ediyor, `offset` bir oluyor ve bu kez 11'i veriyoruz. Üçüncü değerden sonra döngü bir kez daha ilerlemeyi denediğinde üretici `co_return` satırına ulaşıyor.

[Lazy Evaluation Mimarisi]({% post_url 2020-12-17-lazy-evaluation %}) yazısında çarpımı, sonucu kullanacağımız ana kadar ertelemiştik. Burada da tüketici bir değer istediğinde iş yapıyoruz. Bu kez saklamamız gerekenler arasında döngünün hangi adımında kaldığımız da var. Örneği küçük tutmak için üretilen sayıların `int` aralığında kaldığını kabul edelim. Sıfır veya negatif adet verirsek döngüye hiç girmeyeceğiz.

## Kendi `generator<T>` sınıfımızı yazalım

`auto numbers = iota(10, 3);` satırından hemen sonrasına bakalım. Bizim tasarımımızda henüz tek bir sayı bile hesaplanmadı. Elimizde `numbers` nesnesi var. Peki ilk sayıyı istediğimizde kullanılacak olan 10 ve 3 nerede duruyor?

Derleyici bu çağrı için bir *coroutine frame* oluşturuyor. Değer olarak verdiğimiz `first` ve `count` parametrelerinin kopyaları burada. Gövdeye girip ilk kez durakladığımızda, yaşamı duraklama noktasını aşan `offset` ile devam edilecek konum da bu durumun parçası. Bir parametreyi referansla alsaydık frame o referansı saklardı. Gösterdiği nesnenin ömrünü ayrıca bizim düşünmemiz gerekirdi. [C++20 coroutine tanımı ve parametrelerin ömrü](https://timsong-cpp.github.io/cppwp/n4861/dcl.fct.def.coroutine)

Frame'in içinde bir de tipini bizim belirlediğimiz *promise* nesnesi bulunuyor. Derleyici bu örnekte `generator<T>::promise_type` tipini kullanır. Bir değer üretildiğinde ne yapacağımızı onun `yield_value` metoduna yazalım.

```cpp
std::suspend_always yield_value(T value)
{
    current.emplace(std::move(value));
    return {};
}
```

`co_yield first + offset` yazdığımızda bunun karşılığı `co_await promise.yield_value(first + offset)` olur. Önce sayıyı `current` içine yerleştiriyoruz. Döndürdüğümüz `std::suspend_always` burada duraklama istiyor. Artık tüketici, üreticiyi ilerletmeden `current` içindeki değeri okuyabilir. [C++20’de yield ifadesi](https://timsong-cpp.github.io/cppwp/n4861/expr.yield)

Geriye bu frame'e dışarıdan nasıl erişeceğimiz kalıyor. `std::coroutine_handle<promise_type>` bize hem `promise()` üzerinden saklanan sayıya erişme hem de `resume()` ile yürütmeyi sürdürme imkânı veriyor. Handle kopyalanabilir ve sahiplik üstlenmez. Biz frame'in temizlenmesini `generator` sınıfına bırakacağız. Iterator ise aynı frame'i yalnızca dolaşmak için kullanacak.

Bu parçaları yerlerine koyduğumuzda `for` döngüsündeki çağrı sırasını izleyebiliriz.

1. **`iota(10, 3)`** çağrısında promise'in `get_return_object()` metodu, handle'ı taşıyan generator'ı oluşturur. Ardından `initial_suspend()` için `std::suspend_always` döndürdüğümüzden fonksiyonun gövdesine girmeden çağırana döneriz.
2. **`begin()`** ilk kez çağrıldığında iterator, handle üzerinden `resume()` çağırır. Üretici ilk `co_yield` noktasına kadar çalışır. `*it` ile okuduğumuz 10, az önce `current` içine koyduğumuz sayıdır.
3. **`++it`** aynı handle üzerinden tekrar `resume()` çağırır. İkinci sayıya geçmek için yeni bir `iota` çağrısına veya önceki sayıları tutan bir kaba ihtiyacımız yok. Bu iterator tek geçişlidir. İki kopyasını alıp birini ilerletirsek ikisi de aynı üreticinin o anki değerini görür.

## Döngüden erken çıkarsak coroutine'e ne olur?

Önce üç sayıyı da kullanalım. Son `++it` çağrısında `iota` içindeki döngü biter ve `co_return`, promise'in `return_void()` metodunu çağırır. Ardından `final_suspend()` ile son kez duraklarız. Bu noktada `handle.done()` doğru döner. Böylece iterator sona ulaştığını bilir ve bir daha `resume()` çağırmaz. Frame'i serbest bırakma işi, generator kapsamdan çıktığında onun yıkıcısındaki `destroy()` çağrısına aittir.

Şimdi ilk turda `break` yazdığımızı düşünelim. Üretici hâlâ ilk `co_yield` noktasında. Tüketici döngüden çıkınca `++it` çağrısı atlanır. Aşağıdaki örnekte geçici generator'ın ömrü de döngüyle birlikte biter. Yıkıcı, duraklatılmış frame'i temizlerken o anda yaşayan yerel nesnelerin yıkıcıları çalışır. `co_yield` sonrasındaki kodu çalıştırmaya, hatta `co_return` satırına ulaşmaya gerek kalmaz. Generator'ı isimli bir değişkende tutsaydık temizliğin zamanını o değişkenin ömrü belirlerdi.

Parçaları birleştirip iki durumu aynı program içinde deneyelim. `current` için `std::optional<T>` kullandım, böylece ilk değer üretilene kadar bir `T` nesnesi oluşturmak gerekmiyor. Üretici gövdesinde exception oluşursa `unhandled_exception()` onu saklıyor. Iterator, `resume()` çağrısından döner dönmez bu hatayı tüketiciye iletiyor.

```cpp
#include <coroutine>
#include <exception>
#include <iostream>
#include <iterator>
#include <optional>
#include <utility>

template <typename T>
class generator {
public:
    struct promise_type;
    using handle_type = std::coroutine_handle<promise_type>;

    struct promise_type {
        std::optional<T> current;
        std::exception_ptr error;

        promise_type() = default;

        generator get_return_object()
        {
            return generator{handle_type::from_promise(*this)};
        }

        std::suspend_always initial_suspend() noexcept { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }

        std::suspend_always yield_value(T value)
        {
            current.emplace(std::move(value));
            return {};
        }

        void return_void() noexcept {}
        void unhandled_exception() noexcept { error = std::current_exception(); }

        // Bu üreticide her ara duraklama bir değer sunmalı.
        template <typename U>
        void await_transform(U&&) = delete;
    };

    struct iterator {
        handle_type handle;

        const T& operator*() const { return *handle.promise().current; }

        iterator& operator++()
        {
            handle.resume();
            if (handle.promise().error) {
                std::rethrow_exception(handle.promise().error);
            }
            return *this;
        }

        bool operator==(std::default_sentinel_t) const
        {
            return !handle || handle.done();
        }
    };

    generator(const generator&) = delete;
    generator(generator&& other) noexcept
        : handle_(std::exchange(other.handle_, {})) {}

    ~generator()
    {
        if (handle_) {
            handle_.destroy();
        }
    }

    iterator begin()
    {
        iterator it{handle_};
        if (handle_ && !handle_.done() && !handle_.promise().current) {
            ++it;
        }
        return it;
    }

    std::default_sentinel_t end() const { return {}; }

private:
    explicit generator(handle_type handle) : handle_(handle) {}
    handle_type handle_;
};

generator<int> iota(int first, int count)
{
    for (int offset = 0; offset < count; ++offset) {
        co_yield first + offset;
    }
    co_return;
}

int main()
{
    for (int n : iota(10, 3)) {
        std::cout << n << '\n';
    }

    for (int n : iota(20, 3)) {
        std::cout << n << '\n';
        break;
    }
}
```

```text
10
11
12
20
```

Örneği `generator.cpp` olarak kaydedip `c++ -std=c++20 generator.cpp -o generator` komutuyla derleyebilirsiniz. İkinci döngüde 20 ekrana yazıldıktan sonra doğrudan çıkıldığı için 21 hiç hesaplanmadı. Bir ayrıntıya daha dikkat edelim. `*it` promise'in sakladığı nesneye referans veriyor. Elimizdeki değerle bir sonraki adımda da çalışacaksak, örnekteki `int n` gibi bir kopyasını almalıyız. Her ilerlemede aynı `current` alanına yeni bir nesne yerleştiriyoruz.

Bu küçük sınıfı range tabanlı `for` ile kullanmak üzere yazdım. Iterator her `resume()` sonrasında ya yeni bir değer ya da dizinin sonunu görmeyi bekliyor. Bu yüzden promise'te `await_transform` metodunu silerek gövdede ayrıca `co_await` yazılmasını engelledim. `co_yield` ile başlangıç ve bitiş duraklamaları için dilin oluşturduğu beklemeler bu metottan geçmez. Socket örneğinde ise tam da böyle bir ara duraklamaya ihtiyacımız var. [C++20 await kuralları](https://timsong-cpp.github.io/cppwp/n4861/expr.await)

## `co_await` ile socket örneğine geri dönelim

Generator'da bir sonraki adımı tüketici istiyordu. Socket'ten okurken devam etme zamanını ne belirleyecek? Bağlantı kurulur kurulmaz sunucu veri göndermek zorunda değil. İstemcimiz okumayı başlatsın, ancak gönderilecek bayt sayısını yalnızca okuma tamamlandığında öğrensin.

Aşağıdaki Boost.Asio istemcisi, yerel makinede 9000 portunu dinleyen ve bağlantıyı kabul ettikten sonra veri gönderen bir sunucuyla çalışır. İlk okumada aldığı baytları geri yazar ve kapanır. TCP'de bir okuma, karşı tarafın gönderdiği mesajın yalnızca bir kısmını getirebilir.

```cpp
#include <array>
#include <exception>
#include <iostream>
#include <boost/asio.hpp>

namespace asio = boost::asio;
using tcp = asio::ip::tcp;

asio::awaitable<void> echo_once(tcp::endpoint peer)
{
    tcp::socket socket(co_await asio::this_coro::executor);
    co_await socket.async_connect(peer, asio::use_awaitable);       // (1)

    std::array<char, 1024> packet;
    auto size = co_await socket.async_read_some(                    // (2)
        asio::buffer(packet), asio::use_awaitable);

    co_await asio::async_write(socket, asio::buffer(packet, size),  // (3)
                               asio::use_awaitable);
}

int main()
{
    asio::io_context io;
    tcp::endpoint peer{asio::ip::address_v4::loopback(), 9000};
    auto finished = asio::co_spawn(io, echo_once(peer), asio::use_future);
    io.run();
    try {
        finished.get();
    } catch (const std::exception& error) {
        std::cerr << error.what() << '\n';
        return 1;
    }
}
```

Bu akışı denemek için ayrı bir terminalde `nc -l 9000` ile bir dinleyici başlatabilirsiniz. İstemciyi çalıştırdıktan sonra dinleyiciye bir satır yazıp Enter’a bastığınızda istemcinin geri gönderdiği baytları aynı terminalde görürsünüz.

**(1)** Bağlantının kurulması ile **(2)** ilk okumanın başlaması arasındaki ilişkiyi artık doğrudan iki satırın sırası anlatıyor. `async_read_some` için verdiğimiz `use_awaitable`, işlemin sonucunu `co_await` ile alabilmemizi sağlıyor. Okuma tamamlandığında `size` kaç bayt geldiğini içeriyor. **(3)** Böylece tamponun sadece dolu kısmını gönderiyoruz. Yazma tamamlanana kadar `packet` hayatta kalıyor, çünkü bu noktada hâlâ aynı coroutine'in kapsamındayız. Bağlantı, okuma veya yazma başarısız olursa Asio hatayı exception olarak iletiyor. `co_spawn` için seçtiğimiz `use_future` sayesinde bu hata `main` içindeki `finished.get()` çağrısına ulaşıyor. [Boost.Asio’da C++20 coroutine desteği](https://www.boost.org/doc/libs/latest/doc/html/boost_asio/overview/composition/cpp20_coroutines.html)

Burada iki ayrı tipi ayırmak faydalı. `echo_once` çağrısının dönüş tipi `asio::awaitable<void>`. Fonksiyonun içinde **beklediğimiz** okuma işlemi ise bize bir bayt sayısı veriyor. Kendi `iota` örneğimizde çağırana dönen `generator<int>` üzerinde yalnızca dolaşmayı tanımlamıştık. Bir coroutine'in dönüş nesnesine hangi işlemleri sunacağımızı, onu çağıran kodun ihtiyacı belirliyor.

Son olarak okuma satırına bu kez dili uygulayan taraftan bakalım. Derleyicinin bir `co_await` ifadesi için kullandığı nesneye *awaiter* diyoruz. Başlangıçta gördüğümüz “hazır mı, bekleyecek miyiz?” sorusunun karşılığı bu nesnenin üç metodunda bulunuyor. [C++20 await ifadesinin çalışma sırası](https://timsong-cpp.github.io/cppwp/n4861/expr.await)

| Çağrı | Okuma örneğinde ne ifade ediyor? |
| --- | --- |
| `await_ready()` | Awaiter sonucu hemen sunabiliyorsa `true` döner. Bu durumda doğrudan `await_resume()` çağrılır. |
| `await_suspend(handle)` | Sonuç hazır değilse coroutine duraklatılır ve handle bu metoda verilir. Bir I/O awaiter'ı, işlem tamamlandığında coroutine'in devam etmesini burada düzenleyebilir. |
| `await_resume()` | Hemen hazır olan veya beklemesi tamamlanan işlemin sonucunu verir. Okuma ifadesinden aldığımız bayt sayısı burada tüketiciye ulaşır. |

Bu tablo dilin sunduğu seçimleri gösteriyor. Socket tamponunda veri bulunması, Asio'nun tamamlanma bildirimini aynı satırda teslim edeceği anlamına gelmez. Örneğimizde I/O işlemlerini ilerleten `io.run()` çağrısıdır. Okuma beklerken aynı thread başka bir hazır işi çalıştırabilir. O anda hazır iş yoksa event loop yeni bir olay bekleyebilir.

Başta bağlantı kurma, okuma ve yazma adımlarını tek fonksiyonda görmek istiyorduk. `echo_once` içinde her ara değeri kullanacağımız yerde tanımlayabildik. İlk örnekte iterator'ın `++` işlemiyle yaptığımız işi burada, okuma tamamlandığında Asio üstleniyor. Böylece başlangıçtaki soruya da dönebiliriz. Sunucudan henüz veri gelmediyse `echo_once` okuma satırında bekliyor. Aynı thread o sırada başka bir bağlantıyı işleyebiliyor. Bizim geri yazma satırımıza ise ancak kaç bayt okuduğumuz belli olduğunda sıra geliyor.
