Welcome to the CRUD-Java-Web wiki!  
Berikut Langkah, demi langkah untuk membuat crud suatu project di java web
1. Masuk ke link berikut untuk generate project secara otomatis https://start.spring.io/  
2. Berikut penjelasannya : 
   * Group : nama Domain tapi di balik dan dot(.)terakhir merupakan nama aplikasinya  
   * Artifact : nama aplikasi  
   * Dependencies : library yang hendak dipakai itu apa, dan secara otomatis akan mengembed librarynya. Dalam hal ini hanya dependency web yang dibutuhkan.
3. Setelah proyek di import, maka akan otomatis dependencynya di download dari internet, dan jika ada dependency/library yang hendak digunakan, masukkan  
   kedalam file "**pom.xml**".
4. Jalankan file java Applicationnya, kemudian masuk ke dalam localhost yang dituju setelah di run.
   Seperti :   
2020-09-21 15:26:35.250  INFO 18980 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''  
2020-09-21 15:26:35.266  INFO 18980 --- [           main] i.g.k.s.a.AplikasiSiupApplication        : Started AplikasiSiupApplication in 2.77 seconds (JVM running for 5.302)

5. Setelah link : http://localhost:8080/ dibuka, maka pertama akan ada page yang menampilkan whitelabel error page. Itu dikarenakan belum membuat apa apa text htmlnya.
6. Kemudian untuk menaruh file html, kita membuatnya di dalam folder src/test/resources/static. Dan buat file dengan nama index.html
7. Jika terjadi port tidak kebaca, maka masuk ke file application.properties, dan ketik server.port=8081
8. Untuk file resources, digunakan untuk tempat image,konfigurasi, dll.
9. Untuk membuat akses request http, maka buat konsep MVC dengan membuat folder Model, Controller, dan View. Untuk request http masuk ke dalam folder controller, dan buat anotasi controller di file javanya.
10. Berikut contoh code simple request htttp controller.
     
@Controller  
public class WaktuController {  
	@GetMapping("/waktu")  
	@ResponseBody  
	public String sekarang() {  
		SimpleDateFormat formatterwaktu = new SimpleDateFormat("EEE,dd MMMM yyyy");  
		return formatterwaktu.format(new Date());  
	}  
	

}  
Controller : supaya diproses 
Get Mapping : untuk menghandle url apa. 
ResponseBody : Membuat outputnya langsung di keluarin tanpa melempar ke file html. Jika tanpa ResponseBody, maka akan meminta html template
















