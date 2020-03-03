# Monorepos Nedir?
<p align="center">
  <img src="https://codefresh.io/wp-content/uploads/2018/06/image4.jpg" alt="what is monorepos">
</p>
Tanımlar değişmekle birlikte, çok geniş anlamda konuşursak, Monorepos, bir şekilde ilişkili olabilecek veya olmayabilecek birden fazla projenin kodunu tutan tek bir havuzdur. Bir Monorepos'da yönetilen projeler birbirine bağımlı olabilir (React ve react-dom paketi gibi) veya tamamen birbiriyle ilişkisiz olabilirler (Google arama algoritması ve Angular gibi, yalnızca her ikisi de Google projeleri olduğundan).

Örneğin, web sitelerinin kodunu, iOS ve Android uygulamalarını ve her ikisini de destekleyen API'yi tek bir büyük depoda yöneten bir kuruluş olabilir. Bu ilk başta korkutucu gelse de, Google, Facebook ve Twitter gibi büyük teknoloji şirketlerinin muazzam kod tabanlarının karmaşıklığını yönetmek için Monorepos yaklaşımını seçmelerinin bir nedeni olmalı.

Ancak düzinelerce ilgili ve ilgisiz projeden oluşan devasa kod tabanlarını yönetmek, Monorepos'un parladığı tek kullanım durumu değil, aynı zamanda Monorepos yaklaşımını uygulamaktan faydalanabilecek daha küçük projeler de var.

React, Ember veya Symfony gibi, paketler halinde ek bileşenler ve işlevsellik ile genişletilebilen bir çekirdek paketten oluşan projeleri hayal edin. Projelerin temel işlevlerini ve isteğe bağlı bileşenlerini tek bir depoda yönetmek, kodu korumayı ve her şeyi senkronize tutmayı çok daha kolay hale getirir.

Bir (teknoloji) şirketinin tüm kodlarını saklamak için bir Monorepos kullanması veya bir proje düzeyinde bir Monorepos yaklaşımı kullanmak, oldukça farklı kullanım durumları olduğundan, doğaları hakkında daha belirleyici olmak için iki terim girdim: Organizasyonun büyüklüğü bakımından büyük boyuttaki “**Monstrous/Monster Monorepos**” ve bir projenin temel işlevselliğini ve tüm resmi bileşenlerini yönetmek için depoları tek kullanılan “**Project Monorepos**”.

Bu dokümanın ilerleyen bölümlerinde Project Monorepos'a odaklanılacaktır çünkü deneyimin kazanılacağı alan burasıdır.