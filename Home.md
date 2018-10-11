# Nedir?
* JUnit uygulamaya ait birim testlerin yazılması için kullanılır. 

# Ne için kullanılır?
* Neden Mock kullanılır: Birim testi sadece bir birimi test eder. Mock sayesinde o birim içerisindeki diğer nesnelerin yan etkisi olmaması sağlanır. Gerçek nesneler yavaş olup, mock nesneler hızlı geri bildirim verirler. Gerçek nesneler beklenmedik durumlar ortaya çıkarabilir. Gerçek nesneler yapılandırılması zordur. 


# Terimler
* Mock : gerçek sınıfın bire bir taklit eden nesnedir. Mockito, Jmock, PowerMock,  EasyMock kütüphaneleri vardır. 
* Spy : gerçek ve mock nesne beraber çalışabilir.

## Mockito
* Nesnelerin mock'lanmasını sağlayan bir kütüphanedir.

## AssertJ
* Assertion işlemleri yapmamızı sağlayan bir kütüphanedir. assertJ için tüm eşleşmeler assertThat içerisinde yazılır.
* * assertThat(text1.text)
                 .describedAs("Bu bir hata")
                 .isEqualTo("Istanbul")
                 .startsWith("Ist")
                 .contains("tan")
                 .containsOnlyOnce("tan")
                 .doesNotContain("Bursa")
                 .doesNotHaveDuplicates();
* * assertThat(sehirler)
                 .have(turkSehirleri());
* * private Condition<? super String> turkSehirleri(){
      return new Condition<string>{
      @Override
      public boolean matches(string s){
         return turkSehirlerListesi.contains(s)
    }}}
* * assertThat(items).extracting("name").contains("john","march");
* * assertThat(items).extracting("name","id").contains(tuple("john",1),tuple("march",5));
* * assertThat(extractProperty("id", Integer.class).from(items)).containsExactly(1,2,3,4,5);
* * File file = new File("path");
* * assertThat(file).exists().canRead().canWrite().hasExtension("txt")
* * assertThat(contentOf(file)).startsWith("Lorem");
* * assertThat(exception).hasMessage("test").isInstanceof(MailServerException.class).hasMessageContaining("error");
* * AbstractAssert objesi kullanılarak customer AssertJ nesnesi oluşturulabilmektedir.

# Uygulama
