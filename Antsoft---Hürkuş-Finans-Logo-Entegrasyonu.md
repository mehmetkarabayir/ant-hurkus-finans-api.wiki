# Antsoft - Hürkuş Finans Logo Entegrasyonu

## Giriş

Ant-Hurkus-Finans-Api uygulaması Web Api servis aracılığıyla Logo Aktarım Arayüzüne onaylanmak üzere veri girişinin sağlanmasını sağlar. 

### Uygulama Web Adresi:  http://localhost:81/api/Logo

## Güvenlik

Uygulama Basic-Authentication mantığı ile çalışmaktadır. Metotlara "Authorization" parametresi olarak size verilecek olan sabit veriyi girmeniz durumunda ilgili metodu kullanabiliyor olacaksınız.

## Uygulama Metodları

Uygulama da 3 adet metot bulunmaktadır.

### 1- CheckApi()
"GET" metodu ile çalışır. Uygulamanın alive "çalışıyor" olduğunun bilgisini geri döner. Herhangi bir ekstra işlemi yoktur.

### 2- CreateVirman(Virman virman)
Uygulama arayüzüne aktarılacak olan VİRMAN işlemlerinin oluşturulmasında kullanılır. Virman sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### Virman Sınıfı
<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)
<b>AuxilCode</b> : İşlemi yapan kullanıcı bilgisi. (Ör: Karolin)
<b>AuthCode</b> : İşlem tipi bilgisi (Ör: Virman)
<b>Description</b> : İşlem açıklaması (Ör: 04.05.2017 tarihli İşBankası>Garanti Virman İşlemi)
<b>VirmanLines</b> : Virman işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir.

<b>VirmanLines Sınıfı</b>
<b>BankAccCode</b> : Banka hesap bilgisi. (Ör: 01    001) - (String)
<b>Description</b> : İşlem satırına ait detay (açıklama) bilgisi (Ör: İşbankası > Garanti Virman) - (String)
<b>Currency</b> : Döviz tipi bilgisi (Ör: EUR, USD, TRY) - (String)
<b>DebitOrCredit</b> : Enum tipinde veri tutar. (Ör: Debit, Credit) - (Enum)
<b>Amount</b> : İşlem tutarı bilgisi. (Ör: 3943024.12) - (Double)
<b>TcXrate</b> : Döviz kuru bilgisi. TL dışında bir para biriminden yapılmışsa işlem, işlemin tabi tutulduğu zamana ait TL karşılığının bilgisi. (Ör: 4.068400)

### 3- CreateHavaleEft(HavaleEft havaleEft)
Uygulama arayüzüne aktarılacak olan HAVALE & EFT işlemlerinin oluşturulmasında kullanılır. HavaleEft sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### HavaleEft Sınıfı

<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)
<b>AuxilCode</b> : İşlemi yapan kullanıcı bilgisi. (Ör: Karolin)
<b>AuthCode</b> : İşlem tipi bilgisi (Ör: GELEN HAVALE)
<b>Description</b> : İşlem açıklaması (Ör: 04.05.2017 tarihli Gelen Havale İşlemi)
<b>HavaleEftLines</b> : Havale & EFT işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir.

<b>HavaleEftLines Sınıfı</b>
<b>BankAccCode</b> : Banka hesap bilgisi. (Ör: 01    001) - (String)
<b>ArpCode</b> : LOGO Cari kod bilgisi. (Ör: 120-01002)
<b>Description</b> : İşlem satırına ait detay (açıklama) bilgisi (Ör: Gelen Havale İşlemi) - (String)
<b>Currency</b> : Döviz tipi bilgisi (Ör: EUR, USD, TRY) - (String)
<b>DebitOrCredit</b> : Enum tipinde veri tutar. (Ör: Debit, Credit) - (Enum)
<b>Amount</b> : İşlem tutarı bilgisi. (Ör: 3943024.12) - (Double)
<b>TcXrate</b> : Döviz kuru bilgisi. TL dışında bir para biriminden yapılmışsa işlem, işlemin tabi tutulduğu zamana ait TL karşılığının bilgisi. (Ör: 4.068400)