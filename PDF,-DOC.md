* [MIME Types List](http://www.freeformatter.com/mime-types-list.html)

### PDF

* http://stackoverflow.com/questions/2456344/display-pdf-within-app-on-android

* [Климов. Открытие через сторонние приложения. Генерация pdf](http://developer.alexanderklimov.ru/android/pdf.php)

В Android 5.0 появился новый класс android.graphics.pdf.PdfRenderer, позволяющий выводить содержимое PDF-файла. Теперь не нужно использовать сторонние библиотеки.
* [Климов pdfrender](http://developer.alexanderklimov.ru/android/pdfrenderer.php)
* [google sample pdf (minSdkVersion = 21)](http://developer.android.com/samples/PdfRendererBasic/index.html)
* [voghDev/PdfViewPager](https://github.com/voghDev/PdfViewPager)  Либа основанная на PdfRender (>= 5.0), предоставляет просмотр pdf в ViewPager с возможностью зуума. Удобно, но не так симпотично и функционально как использование сторонних приложений, но зато внутри приложения. 

* [Foxit](http://blog.foxitsoftware.com/foxit-pdf-technology-chosen-for-google-open-source/) Предоставляют платное sdk для android, основанное на pdfium (google open source на плюсах) (основанный как раз на разработках foxit ? )

* Currently on github there is a at least one Java library which tries to bind to PDFium https://github.com/mshockwave/PdfiumAndroid  

* https://github.com/joniks/Android-MuPDF судя по всему основана на https://github.com/muennich/mupdf (GNU Affero)

* https://github.com/JoanZapata/android-pdfview  (у меня не корректно отображалась презинтация с этой либой, and now it's also chashes for some pdf files https://github.com/JoanZapata/android-pdfview/issues/199)

* [https://plugpdf.com/](https://plugpdf.com/) Еще одно платное sdk
* [http://www.radaeepdf.com/](http://www.radaeepdf.com/) платное sdk

* https://github.com/itext/itextpdf  - generate pdf 


**Other references:**
* http://www.makeuseof.com/tag/10-tips-pdf-files-google-drive/
* http://lifehacker.com/google-releases-standalone-pdf-viewer-for-those-withou-1689591227

### DOC
* [Apache POI - the Java API for Microsoft Documents](https://poi.apache.org/)
* [Читаем XLSX на Android 5 (ART) c Apache POI XSSF](http://habrahabr.ru/post/267381/)