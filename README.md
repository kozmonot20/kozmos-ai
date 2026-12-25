# 🚀 Kozmos v3.0 — Autonomous Local Windows AI Assistant / Otonom Yerel Windows AI Asistanı

> [🇬🇧 English](#-english) | [🇹🇷 Türkçe](#-türkçe)

---

## 🇬🇧 English

**Kozmos** is a modular, CLI-based autonomous AI assistant for Windows powered by the OpenRouter API. Built with Native Function Calling (Tool Calling), it features a self-healing Python code execution loop, a background daemon scheduler, and full desktop/browser automation.

### ✨ Key Features

* **🧠 Native Tool Calling & Model Fallback:** Eliminates manual JSON parsing errors by using the standard OpenAI tool-calling protocol. Automatically switches to backup models if the primary model fails or hits a rate limit.
* **🔄 Self-Healing Code Execution:** Writes and runs Python scripts inside an isolated workspace (`Desktop/ajan_verileri`). If an error occurs, it reads `stderr`, fixes the code autonomously, and retries.
* **⏰ Background Daemon Scheduler:** Runs silently in the background to execute one-time or recurring daily tasks automatically at scheduled times.
* **🖥️ Full PC & Browser Automation:** Launches Windows apps (`Chrome`, `VS Code`, `Spotify`, etc.), controls keyboard/shortcuts/screenshots via `PyAutoGUI`, and automates web/YouTube tasks with persistent browser profiles via `Playwright`.
* **💾 Persistent Memory:** Stores user preferences and notes locally in `hafiza.json` to maintain context across sessions.
* **🛡️ Security Guardrails:** Regex protection against destructive shell commands, interactive confirmation prompts (`[e/h]`), path traversal prevention, and API key stripping in child processes.

### 🛠️ Installation & Usage

1. **Install dependencies:**
   ```bash
   python -m pip install -r requirements.txt
   python -m playwright install chromium
Kodu dikkatli kullanın.
2. Yardımcı programı çalıştırın:vurmak
python kozmos.py
Kodu dikkatli kullanın.
İlk lansmanda ücretsiz giriş yapın.OpenRouter API Anahtarıİstendiğinde otomatik olarak kaydedilecektir ..env

💬 Dahili Komutlar


Emretmek	Tanım
/otomatik
	Etkileşimli kullanıcı onayını ( ) açar/kapatır.[e/h]
/gorevler
	Planlanmış tüm görevleri ve durumlarını listeler.
/sil <id>
	Planlanmış bir görevi kimliğine göre siler.
/temizle
	Geçerli oturumun sohbet geçmişini temizler (kalıcı bellekte tutar).
/anahtar
	OpenRouter API anahtarınızı günceller.
/cikis
	Tarayıcı örneklerini güvenli bir şekilde kapatır ve programdan çıkar.


🇹🇷 Türkçe

Kozmos, OpenRouter API üzerinden çalışan, Native Function Calling (Tool Calling) mimarisine sahip, kendi kendini iyileştirebilen (self-healing) ve arka planda zamanlanmış görevleri otonom yürütebilen modüler bir Windows CLI yapay zeka asistanıdır.

✨ Öne Çıkan Özellikler

• 🧠 Native Tool Calling & Model Fallback: Manuel JSON ayrıştırma hatalarını ortadan kaldıran yerel fonksiyon çağırma protokolü. Bir model yanıt vermezse veya kota sınırına takılırsa otomatik olarak yedek modele geçer.
• 🔄 Self-Healing Kod Çalıştırma: Yazdığı Python kodlarını izole çalışma dizininde (Desktop/ajan_verileri) çalıştırır; hata alırsa stderr çıktısını okuyarak kodu kendi kendine düzeltip tekrar dener.
• ⏰ Arka Plan Zamanlayıcısı (Daemon Scheduler): Program açık olduğu sürece arka planda çalışır; saati gelen tek seferlik veya günlük rutin görevleri otomatik olarak tetikler.
• 🖥️ Tam PC ve Tarayıcı Otomasyonu: Uygulama başlatma (Chrome, VS Code, Spotify vb.), PyAutoGUI ile klavye/kısayol/ekran görüntüsü kontrolü ve Playwright ile kalıcı oturumlu web/YouTube otomasyonu.
• 💾 Kalıcı Hafıza Sistemi: Tercihlerinizi ve önemli bilgileri yerel hafiza.json dosyasında saklayarak oturumlar arasında sizi tanır.
• 🛡️ Güvenlik Katmanları: Yıkıcı sistem komutlarına karşı regex koruması, kritik işlemlerde kullanıcı onayı ([e/h]), path traversal engeli ve alt süreçlerde API anahtarı gizleme.

🛠️ Kurulum ve Çalıştırma

1. Bağımlılıkları yükleyin:vurmak
python -m pip install -r requirements.txt
python -m playwright install chromium
Kodu dikkatli kullanın.
2. Asistanı başlatın:vurmak
python kozmos.py
Kodu dikkatli kullanın.
İlk çalıştırmada terminal sizden ücretsiz OpenRouter API Anahtarınızı isteyecektir; anahtarı girdiğinizde otomatik olarak .env dosyasına kaydedilir.

💬 Yerleşik Komutlar


Komut	Açıklama
/otomatik
	Kritik işlemler için kullanıcı onayını ([e/h]) açar/kapatır.
/gorevler
	Zamanlanmış tüm görevleri ve durumlarını listeler.
/sil <id>
	Belirtilen ID'ye sahip zamanlanmış görevi siler.
/temizle
	Mevcut oturumdaki sohbet geçmişini sıfırlar (kalıcı hafıza korunur).
/anahtar
	OpenRouter API anahtarınızı günceller.
/cikis
	Tarayıcı oturumlarını güvenle kapatır ve programdan çıkar.


📄 Lisans / Lisans

Licensed under the MIT License. / MIT Lisansı altında lisanslanmıştır.


