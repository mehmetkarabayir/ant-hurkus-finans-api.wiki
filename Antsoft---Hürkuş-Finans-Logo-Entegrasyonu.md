# Antsoft - Hürkuş Finans Logo Entegrasyonu

## Giriş

Ant-Hurkus-Finans-Api uygulaması Web Api servis aracılığıyla Logo Aktarım Arayüzüne onaylanmak üzere veri girişinin sağlanmasını sağlar. 

### Uygulama Web Adresi:  http://localhost:81/api/Logo

## Güvenlik

Uygulama Basic-Authentication mantığı ile çalışmaktadır. Metotlara "Authorization" parametresi olarak size verilecek olan sabit veriyi girmeniz durumunda ilgili metodu kullanabiliyor olacaksınız.

## Uygulama Metodları

Uygulama da 3 adet metot bulunmaktadır.

### 1- ApiCheck()
"GET" metodu ile çalışır. Uygulamanın alive "çalışıyor" olduğunun bilgisini geri döner. Herhangi bir ekstra işlemi yoktur.

### 2- CreateVirman(Virman virman)
Uygulama arayüzüne aktarılacak olan VİRMAN işlemlerinin oluşturulmasında kullanılır. Virman sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### Virman Sınıfı
<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)<br>
<b>AuxilCode</b> : İşlemi yapan kullanıcı bilgisi. (Ör: Karolin)<br>
<b>AuthCode</b> : İşlem tipi bilgisi (Ör: Virman)<br>
<b>Description</b> : İşlem açıklaması (Ör: 04.05.2017 tarihli İşBankası>Garanti Virman İşlemi)<br>
<b>FinanceFicheType</b> : Talimat adı. <br>
<b>InstructionNo</b> : Hürkuş Finans programında tutulan kullanıcıların görebildiği Talimat Numarası bilgisi.<br>
<b>VirmanLines</b> : Virman işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir.<br><br>

<b>VirmanLines Sınıfı</b><br>
<b>FinanceAccountId</b> : Hürkuş Finans programında tutulan banka hesap bilgisine ait tekil numara. (ID) - (Int)<br>
<b>Description</b> : İşlem satırına ait detay (açıklama) bilgisi (Ör: İşbankası > Garanti Virman) - (String)<br>
<b>Currency</b> : Döviz tipi bilgisi (Ör: EUR, USD, TRY) - (String)<br>
<b>DebitOrCredit</b> : Enum tipinde veri tutar. (Ör: Debit, Credit) - (Enum)<br>
<b>Amount</b> : İşlem tutarı bilgisi. (Ör: 3943024.12) - (Double)<br>
<b>RefBankId</b> : Hürkuş Finans programında tutulan Banka Id bilgisi (Int) <br>


### 3- CreateHavaleEft(HavaleEft havaleEft)
Uygulama arayüzüne aktarılacak olan HAVALE & EFT işlemlerinin oluşturulmasında kullanılır. HavaleEft sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### HavaleEft Sınıfı

<b>Date</b> : İşlem tarih bilgisi. (Ör: 2017-05-04)<br>
<b>AuxilCode</b> : İşlemi yapan kullanıcı bilgisi. (Ör: Karolin)<br>
<b>AuthCode</b> : İşlem tipi bilgisi (Ör: GELEN HAVALE)<br>
<b>Description</b> : İşlem açıklaması (Ör: 04.05.2017 tarihli Gelen Havale İşlemi)<br>
<b>FinanceFicheType</b> : Talimat adı.<br>
<b>InstructionNo</b> : Hürkuş Finans programında tutulan kullanıcıların görebildiği Talimat Numarası bilgisi.<br>
<b>HavaleEftLines</b> : Havale & EFT işlemlerinin detay bilgilerinin tutulduğu jenerik liste türüdür. İçerisinde birden fazla veri olabilir.<br><br>

<b>HavaleEftLines Sınıfı</b><br>
<b>FinanceAccountId</b> : Hürkuş Finans programında tutulan tekil numara bilgisi. (ID) - (Int)<br>
<b>ArpCodeId</b> : Hürkuş Finans programında tutulan Cari kod'a ait tekil numara bilgisi. (ID) (Ör: 1265) - (Int) <br>
<b>Description</b> : İşlem satırına ait detay (açıklama) bilgisi (Ör: Gelen Havale İşlemi) - (String)<br>
<b>Currency</b> : Döviz tipi bilgisi (Ör: EUR, USD, TRY) - (String)<br>
<b>DebitOrCredit</b> : Enum tipinde veri tutar. (Ör: Debit = 0, Credit = 1) (Debit = Gelen Havale , Credit = Gönderilen Havale) - (Enum)<br>
<b>Amount</b> : İşlem tutarı bilgisi. (Ör: 3943024.12) - (Double)<br>
<b>RefBankId</b> : Hürkuş Finans programında tutulan Banka Id bilgisi. <br>

### 4- CreateFinanceLogoRelation(FinanceLogoRel item)
Uygulama arayüzüne aktarılacak olan Hürkuş Hesap Bilgileri oluşturulmasında kullanılır. FinanceLogoRel sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### FinanceLogoRel Sınıfı

<b>AccountId</b> : Hesap kodu bilgisi. Sizin finans programında tutmuş olduğunuz ID değeriniz. (Ör: 1512) <br>
<b>AccountDefinition</b> : Hesap açıklaması bilgisi. Karolin hanımların eşleştirme yapabilmeleri için hesabı anlatan açıklama bilgisi (Ör: ING Bank İstanbul Dudullu, MNG Kargo A.Ş. v.s.)<br>
<b>AccountType</b> : M=Müşteri , B=Banka<br>

### 4- CreateBankLogoRelation(BankLogoRel item)
Uygulama arayüzüne aktarılacak olan Hürkuş Banka Bilgileri oluşturulmasında kullanılır. BankaLogoRel sınıfı türünden veri bekler. Uygulamayı çağıran taraftan gelecek content-type bilgisine bağlı olarak XML ve JSON geri dönüşler yapabilir, aynı şekilde bu tiplerde gönderilen verileri kabul edebilir. Örnekleri JSON olarak veriyor olacağız.

### BankLogoRel Sınıfı
<b>RefBankId</b>: Hürkuş Finans programı tarafında tutulan Banka ID bilgisi. Tekil Bilgi. (int) <br>
<b>BankDefinition</b>: Banka adı bilgisi. (string) <br>



## Uygulama Örnekleri

### ApiCheck()

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CheckApi<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Result</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Thu, 04 May 2017 16:31:34 GMT<br>
Server: Microsoft-IIS/8.5<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
Content-Length: 42<br>
Expires: -1<br>

{"Code":1,"Message":"Success","FicheNo":0}<br>
<br>
### CreateVirman(Virman virman)

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CheckVirman<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
	"Date": "2017-05-05",<br>
	"AuxilCode": "GÜLŞAH",<br>
	"AuthCode": "VİRMAN",<br>
	"Description": "23/01 VİRMAN BURGANBANK",<br>
        "InstructionNo": "A1512",<br>
	"Lines": [{<br>
		"FinanceAccountId": 101,<br>
		"Description": "DENİZBANK EFT",<br>
		"Currency": "TRY",<br>
		"DebitOrCredit": 0,<br>
		"Amount": 2034200,<br>
                "RefBankId": 13
	}, {<br>
		"FinanceAccountId": 103,<br>
		"Description": "HALKBANK EFT",<br>
		"Currency": "TRY",<br>
		"DebitOrCredit": 1,<br>
		"Amount": 2034200,<br>
                "RefBankId": 14
	}]<br>
}<br>

<b>Response</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Wed, 10 May 2017 11:32:58 GMT<br>
Server: Microsoft-IIS/10.0<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcTUVITUVUXERvY3VtZW50c1xWaXN1YWwgU3R1ZGlvIDIwMTJcUHJvamVjdHNcSHVya3VzXEh1cmt1c0ZpbmFuc1dlYkFwaVxIdXJrdXNGaW5hbnNXZWJBcGlcYXBpXExvZ29cQ3JlYXRlVmlybWFu?=<br>
Content-Length: 43<br>
Expires: -1<br>
<br>
{"Code":1,"Message":"Success","FicheNo":19}<br>

<br>
### CreateHavaleEft(HavaleEft fis)

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CreateHavaleEft<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
	"Date": "2017-05-09",<br>
	"AuxilCode": "GÜLŞAH",<br>
	"AuthCode": "GELEN",<br>
	"Description": "23/01 GELEN HAVALELER AKBANK",<br>
        "InstructionNo": "A1512",<br>
	"Lines": [{<br>
		"FinanceAccountId": 118,<br>
		"ArpCode": 1265,<br>
		"Description": "GELEN HAVALE",<br>
		"Currency": "TRY",<br>
		"DebitOrCredit": 0,<br>
		"Amount": 3943024.12,<br>
                "RefBankId": 13<br>
	}]
}

<b>Response</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Wed, 10 May 2017 11:39:24 GMT<br>
Server: Microsoft-IIS/10.0<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcTUVITUVUXERvY3VtZW50c1xWaXN1YWwgU3R1ZGlvIDIwMTJcUHJvamVjdHNcSHVya3VzXEh1cmt1c0ZpbmFuc1dlYkFwaVxIdXJrdXNGaW5hbnNXZWJBcGlcYXBpXExvZ29cQ3JlYXRlSGF2YWxlRWZ0?= <br>
Content-Length: 43<br>
Expires: -1<br>
<br>
{"Code":1,"Message":"Success","FicheNo":20}<br>

### CreateFinanceLogoRelation()

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CreateFinanceLogoRelation<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
	"AccountId": 1512,<br>
	"AccountDefinition": "ING Bank İstanbul Dudullu"<br>
}<br>
<b>Result</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Thu, 04 May 2017 16:31:34 GMT<br>
Server: Microsoft-IIS/8.5<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
Content-Length: 42<br>
Expires: -1<br>

{"Code":1,"Message":"Success","FicheNo":0}<br>
<br>


### CreateBankLogoRelation()

<b>Headers</b><br>
Host: http://localhost:81/api/Logo/CreateBankLogoRelation<br>
Content-Type: application/json<br>
Authorization: Basic YW50c29mdA==<br><br>

<b>Body</b><br>
{<br>
	"RefBankId": 1,<br>
	"BankDefinition": "ING Bank"<br>
}<br>
<b>Result</b><br>
status: 200 OK<br>
Pragma: no-cache<br>
Date: Thu, 04 May 2017 16:31:34 GMT<br>
Server: Microsoft-IIS/8.5<br>
X-AspNet-Version: 4.0.30319<br>
X-Powered-By: ASP.NET<br>
Content-Type: application/json; charset=utf-8<br>
Cache-Control: no-cache<br>
Content-Length: 42<br>
Expires: -1<br>

{"Code":1,"Message":"Success","FicheNo":0}<br>
<br>