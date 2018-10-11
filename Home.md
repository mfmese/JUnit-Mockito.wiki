# Nedir?
* JUnit uygulamaya ait birim testlerin yazılması için kullanılır. Bu sayede 
# Ne için kullanılır?

# Terimler

## AssertJ
* assertJ için tüm eşleşmeler assertThat içerisinde yazılır.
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

# Uygulama
