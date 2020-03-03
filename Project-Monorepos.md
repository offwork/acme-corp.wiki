Twitter veya Facebook gibi büyük ölçekli şirketlerde Monstrous Monorepos ile çalışırken teknik sınırlamalar ve performans değerlendirmeleri büyük bir yük olmakla birlikte, karşılaştırıldığında küçük olan Project Monorepos aynı problemlerle karşılaşmaz veya çok nadiren karşılaşır.

Monorepos, Babel veya React gibi popüler açık kaynaklı projeler tarafından başarıyla kullanılmaktadır. Monolitik kaynak kontrol yaklaşımlarının belirli açık kaynak projeleri arasında popüler olmasının nedenlerinden biri, çok sayıda ilgili projeyi ayrı depolarda yönetmenin oldukça sıkıcı olabilmesidir. Babel deposu 100'den fazla ayrı npm paketi içerir, bu paketlerin her birini kendi Git deposunda tutmak muazzam bir yük olacak ve çok pratik olmayacaktır.


> Her paket tek bir depoda tutulursa, ilgili tüm paketler üzerinde büyük ölçekli yeniden düzenleme işlemleri çok hızlı bir şekilde yapılabilir. **Bunun aksine, birden çok depoya yayılmış tüm paketleri etkileyen bir API'yi değiştirmek, etkilenen depoların her birinde ayrı bir taahhütte bulunması anlamına gelir.**
<p style="text-align: center;"><img src="https://miro.medium.com/max/2320/1*gwsWee14c8-iO2RPDyH-Kg.jpeg"/></p>