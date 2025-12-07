📘 LearnIng — Kelime Öğrenme Uygulaması

LearnIng, İngilizce–Türkçe kelime öğrenmeyi eğlenceli hale getirmek için geliştirilmiş bir Java Swing masaüstü uygulamasıdır.
Uygulama; kelime eşleştirme oyunu, mini quiz, favori kelimeler listesi ve hoş bir karşılama ekranı içerir.

🧩 Özellikler
🔹 1. WelcomePanel – Karşılama Ekranı

Modern görünümlü bir açılış paneli.

Orta ekranda büyük "LearnIng" başlığı.

Lacivert tema, özel yazı tipi ve responsive yapı.

🔹 2. WordMatch – Kelime Eşleştirme Oyunu

İngilizce kelimeler ile Türkçe anlamlarını eşleştirmeye dayalı oyun.

Her eşleşmede anlık skor artışı.

Doğru eşleşmede yeşil, yanlışta kırmızı renk geri bildirimi.

Tüm kelimeler doğru eşleştiğinde kazandınız bildirimi.

Kelime anlamları her açılışta karıştırılır (shuffle).

🔹 3. WordQuiz – Mini Quiz

Rastgele seçilen kelimenin doğru anlamını bulma oyunu.

Her soru için 2 şıklı cevap.

Doğru/yanlış popup bildirimleri.

Kelimeler “Favorilere Ekle” butonu ile favori listesine eklenebilir.

🔹 4. WordsPanel – Favori Kelimeler

Kullanıcının quiz ekranındaki kelimeleri kaydedebileceği panel.

Scrollable liste yapısı.

Her eklenen kelime anında görünür.

🛠️ Kullanılan Teknolojiler
Teknoloji	Açıklama
Java 8+	Ana geliştirme dili
Swing	Arayüz bileşenleri
AWT	Renk, font, mouse event işleme
OOP Tasarımı	Panel bazlı modüler mimari



Her panel ayrı bir sınıf olarak tasarlanmıştır ve kolay genişletilebilir.

▶️ Çalıştırma Talimatı

Projeyi IDE’ye (IntelliJ / Eclipse / NetBeans) ekleyin.

Main sınıfını oluşturarak panelleri bir JFrame içine ekleyin:

public class Main {
    public static void main(String[] args) {
        JFrame frame = new JFrame("LearnIng App");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(600, 600);
        frame.add(new WelcomePanel());
        frame.setVisible(true);
    }
}


Uygulama başarılı şekilde açılacaktır.

