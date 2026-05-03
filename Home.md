<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Türkçeye Geçen Yabancı Kelimeler Sözlüğü</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
            overflow: hidden;
        }

        header {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        header h1 {
            font-size: 2.2em;
            margin-bottom: 8px;
            letter-spacing: -0.5px;
        }

        header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .search-section {
            padding: 30px;
            background: #fafafa;
            border-bottom: 1px solid #eee;
        }

        .search-box {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        #searchInput {
            flex: 1;
            min-width: 250px;
            padding: 16px 20px;
            border: 2px solid #e0e0e0;
            border-radius: 50px;
            font-size: 1.1em;
            transition: all 0.3s ease;
            outline: none;
            background: white;
        }

        #searchInput:focus {
            border-color: #e74c3c;
            box-shadow: 0 0 0 4px rgba(231, 76, 60, 0.1);
        }

        #searchBtn {
            padding: 16px 30px;
            background: #e74c3c;
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
        }

        #searchBtn:hover {
            background: #c0392b;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
        }

        #randomBtn {
            padding: 16px 25px;
            background: #3498db;
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            white-space: nowrap;
        }

        #randomBtn:hover {
            background: #2980b9;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(52, 152, 219, 0.4);
        }

        .filter-hint {
            margin-top: 12px;
            font-size: 0.9em;
            color: #777;
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: wrap;
        }

        .filter-hint span {
            background: #ecf0f1;
            padding: 4px 12px;
            border-radius: 20px;
            cursor: pointer;
            transition: 0.2s;
        }

        .filter-hint span:hover {
            background: #e74c3c;
            color: white;
        }

        .stats {
            padding: 15px 30px;
            background: #fff;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            color: #666;
            font-size: 0.95em;
        }

        .results {
            padding: 20px 30px;
            max-height: 60vh;
            overflow-y: auto;
        }

        .kelime-karti {
            background: #fff;
            border: 1px solid #eee;
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 15px;
            transition: all 0.3s ease;
            border-left: 4px solid #3498db;
        }

        .kelime-karti:hover {
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
            transform: translateX(4px);
        }

        .yabanci-kelime {
            font-size: 1.4em;
            font-weight: 700;
            color: #2c3e50;
            margin-bottom: 6px;
        }

        .turkce-karsilik {
            font-size: 1.2em;
            color: #27ae60;
            font-weight: 600;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .turkce-karsilik .etiket {
            font-size: 0.7em;
            background: #27ae60;
            color: white;
            padding: 2px 10px;
            border-radius: 20px;
            font-weight: 400;
        }

        .anlam {
            color: #555;
            line-height: 1.6;
            font-size: 1em;
        }

        .koken {
            display: inline-block;
            margin-top: 10px;
            background: #f1f2f6;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            color: #777;
        }

        .no-result {
            text-align: center;
            padding: 50px;
            color: #999;
            font-size: 1.2em;
        }

        .highlight {
            background: #ffeaa7;
            padding: 0 2px;
            border-radius: 3px;
        }

        footer {
            padding: 20px 30px;
            text-align: center;
            color: #999;
            font-size: 0.85em;
            border-top: 1px solid #eee;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 1.6em;
            }
            .search-box {
                flex-direction: column;
            }
            .kelime-karti {
                padding: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🌍 Türkçedeki Yabancı Kelimeler</h1>
            <p>Yabancı kökenli kelimeler, anlamları ve Türkçe karşılıkları</p>
        </header>

        <div class="search-section">
            <div class="search-box">
                <input type="text" id="searchInput" placeholder="Kelime ara... (örn: online, selfie, download)" autofocus>
                <button id="searchBtn">🔍 Ara</button>
                <button id="randomBtn">🎲 Rastgele Kelime</button>
            </div>
            <div class="filter-hint">
                <strong>Hızlı filtre:</strong>
                <span data-filter="ingilizce">İngilizce</span>
                <span data-filter="fransizca">Fransızca</span>
                <span data-filter="arapca">Arapça</span>
                <span data-filter="italyanca">İtalyanca</span>
                <span data-filter="hepsi">Tümü</span>
                <span style="background:#27ae60;color:white;" data-filter="karsiligi-var">Karşılığı olanlar</span>
            </div>
        </div>

        <div class="stats" id="stats">
            <span id="toplamSayi">Toplam: 0 kelime</span>
            <span id="sonucSayisi"></span>
        </div>

        <div class="results" id="resultsContainer">
            <div class="no-result">Aramak için bir kelime yazın veya rastgele düğmesini kullanın.</div>
        </div>

        <footer>
            💡 Bu sözlük; Türk Dil Kurumu önerileri ve yaygın kullanım esas alınarak hazırlanmıştır.
        </footer>
    </div>

    <script>
        // --- VERİ HAVUZU ---
        const kelimeler = [
            {
                yabanci: "selfie",
                karsilik: "özçekim",
                anlam: "Bir kişinin kendi fotoğrafını çekmesi, genellikle akıllı telefon ile.",
                koken: "İngilizce"
            },
            {
                yabanci: "online",
                karsilik: "çevrimiçi",
                anlam: "İnternete bağlı olma durumu, canlı bağlantı hâli.",
                koken: "İngilizce"
            },
            {
                yabanci: "download",
                karsilik: "indirme",
                anlam: "İnternetten bilgisayara veya telefona dosya aktarma işlemi.",
                koken: "İngilizce"
            },
            {
                yabanci: "upload",
                karsilik: "yükleme",
                anlam: "Bilgisayardan internete dosya gönderme işlemi.",
                koken: "İngilizce"
            },
            {
                yabanci: "computer",
                karsilik: "bilgisayar",
                anlam: "Verileri işleyip depolayan elektronik cihaz.",
                koken: "İngilizce"
            },
            {
                yabanci: "printer",
                karsilik: "yazıcı",
                anlam: "Bilgisayardaki belgeleri kâğıda basan cihaz.",
                koken: "İngilizce"
            },
            {
                yabanci: "mouse",
                karsilik: "fare (bilgisayar)",
                anlam: "Bilgisayarda imleci hareket ettirmeye yarayan aygıt.",
                koken: "İngilizce"
            },
            {
                yabanci: "keyboard",
                karsilik: "klavye",
                anlam: "Bilgisayara veri girmek için tuş takımı.",
                koken: "İngilizce"
            },
            {
                yabanci: "software",
                karsilik: "yazılım",
                anlam: "Bilgisayarın çalışmasını sağlayan programlar bütünü.",
                koken: "İngilizce"
            },
            {
                yabanci: "hardware",
                karsilik: "donanım",
                anlam: "Bilgisayarın fiziksel parçalarının tümü.",
                koken: "İngilizce"
            },
            {
                yabanci: "spam",
                karsilik: "yığın ileti / istenmeyen e-posta",
                anlam: "Çok sayıda kişiye izinsiz gönderilen tanıtım veya dolandırıcılık e-postası.",
                koken: "İngilizce"
            },
            {
                yabanci: "link",
                karsilik: "bağlantı",
                anlam: "Web sayfaları arasında geçiş sağlayan tıklanabilir metin veya görsel.",
                koken: "İngilizce"
            },
            {
                yabanci: "e-mail",
                karsilik: "e-posta / elektronik posta",
                anlam: "İnternet üzerinden gönderilen dijital mektup.",
                koken: "İngilizce"
            },
            {
                yabanci: "like",
                karsilik: "beğeni",
                anlam: "Sosyal medyada bir gönderiyi beğenme işareti.",
                koken: "İngilizce"
            },
            {
                yabanci: "hashtag",
                karsilik: "etiket (#)",
                anlam: "Sosyal medyada konuları gruplandırmak için kullanılan # işaretiyle başlayan sözcük.",
                koken: "İngilizce"
            },
            {
                yabanci: "trend",
                karsilik: "eğilim / gündem",
                anlam: "Belirli bir dönemde popüler olan konu veya davranış.",
                koken: "İngilizce"
            },
            {
                yabanci: "startup",
                karsilik: "yeni girişim",
                anlam: "Yenilikçi fikirle kurulan, hızlı büyüme hedefli şirket.",
                koken: "İngilizce"
            },
            {
                yabanci: "check-up",
                karsilik: "genel sağlık taraması",
                anlam: "Kişinin genel sağlık durumunu değerlendiren kapsamlı muayene.",
                koken: "İngilizce"
            },
            {
                yabanci: "bodyguard",
                karsilik: "koruma / özel koruma",
                anlam: "Bir kişinin güvenliğini sağlayan profesyonel görevli.",
                koken: "İngilizce"
            },
            {
                yabanci: "full",
                karsilik: "tam / dolu",
                anlam: "Tamamen dolu olma durumu, eksiksiz.",
                koken: "İngilizce"
            },
            {
                yabanci: "absürt",
                karsilik: "saçma",
                anlam: "Akla ve mantığa aykırı olan, gülünç derecede anlamsız.",
                koken: "Fransızca"
            },
            {
                yabanci: "aksesuar",
                karsilik: "tamamlayıcı parça / süs eşyası",
                anlam: "Kıyafeti tamamlayan çanta, kemer, takı gibi eşyalar.",
                koken: "Fransızca"
            },
            {
                yabanci: "ajanda",
                karsilik: "günlük / takvim defteri",
                anlam: "Plan ve notların tutulduğu tarih sıralı defter.",
                koken: "Fransızca"
            },
            {
                yabanci: "ambulans",
                karsilik: "cankurtaran",
                anlam: "Hasta veya yaralı taşımak için özel donanımlı araç.",
                koken: "Fransızca"
            },
            {
                yabanci: "ampul",
                karsilik: "ışık şişesi / lamba",
                anlam: "Elektrikle ışık veren cam balon.",
                koken: "Fransızca"
            },
            {
                yabanci: "anahtar (kumanda)",
                karsilik: "uzaktan kumanda",
                anlam: "Cihazları uzaktan kontrol etmeye yarayan alet. (Bu kullanım yabancı kökenli algısı yaratabilir ama 'kumanda' İtalyanca kökenlidir.)",
                koken: "İtalyanca (kumanda)"
            },
            {
                yabanci: "asansör",
                karsilik: "yukarı-aşağı taşıyıcı / kaldıraç",
                anlam: "Binalarda katlar arası dikey taşıma aracı.",
                koken: "Fransızca"
            },
            {
                yabanci: "bagaj",
                karsilik: "yük / eşya bölümü",
                anlam: "Taşıtlarda eşyaların konulduğu bölüm veya yolcu eşyaları.",
                koken: "Fransızca"
            },
            {
                yabanci: "banknot",
                karsilik: "kâğıt para",
                anlam: "Merkez bankasınca basılan kâğıt para.",
                koken: "İngilizce"
            },
            {
                yabanci: "bateri",
                karsilik: "davul takımı",
                anlam: "Birden fazla davul ve zilden oluşan vurmalı çalgı grubu.",
                koken: "Fransızca"
            },
            {
                yabanci: "beton",
                karsilik: "kum-çakıl karışımı / dondurulmuş harç",
                anlam: "Çimento, kum ve suyun karıştırılmasıyla elde edilen yapı malzemesi.",
                koken: "Fransızca"
            },
            {
                yabanci: "bisiklet",
                karsilik: "çiftteker / velespit (eski)",
                anlam: "Pedal gücüyle hareket eden iki tekerlekli taşıt.",
                koken: "Fransızca"
            },
            {
                yabanci: "blender",
                karsilik: "karıştırıcı / öğütücü",
                anlam: "Yiyecekleri parçalayıp karıştıran mutfak aleti.",
                koken: "İngilizce"
            },
            {
                yabanci: "blok",
                karsilik: "yapı adası / bölüm",
                anlam: "Şehir planında bir bütün oluşturan yapılar topluluğu.",
                koken: "Fransızca"
            },
            {
                yabanci: "butik",
                karsilik: "özel giyim mağazası",
                anlam: "Genellikle özgün tasarım ürünler satan küçük mağaza.",
                koken: "Fransızca"
            },
            {
                yabanci: "çant",
                karsilik: "el çantası",
                anlam: "Küçük eşyaları taşımak için kullanılan moda aksesuarı.",
                koken: "Fransızca (sac à main yerine kısaca)"
            },
            {
                yabanci: "data",
                karsilik: "veri",
                anlam: "Bilgi işlemde kullanılan ham bilgi parçacıkları.",
                koken: "İngilizce"
            },
            {
                yabanci: "deodorant",
                karsilik: "ter önleyici / koku giderici",
                anlam: "Vücut kokusunu önlemek için kullanılan kozmetik ürün.",
                koken: "İngilizce"
            },
            {
                yabanci: "dizayn",
                karsilik: "tasarım",
                anlam: "Bir ürünün veya yapının estetik ve işlevsel planlaması.",
                koken: "İngilizce"
            },
            {
                yabanci: "doküman",
                karsilik: "belge",
                anlam: "Yazılı veya basılı bilgi taşıyan materyal.",
                koken: "Fransızca"
            },
            {
                yabanci: "editör",
                karsilik: "düzenleyici / yayımcı",
                anlam: "Yazılı, görsel içeriği düzenleyen kişi.",
                koken: "Fransızca"
            },
            {
                yabanci: "ekspres",
                karsilik: "hızlı / duraksız",
                anlam: "Duraklarda durmayan veya çok hızlı olan ulaşım aracı.",
                koken: "İngilizce"
            },
            {
                yabanci: "faks",
                karsilik: "belgegeçer",
                anlam: "Telefon hattı üzerinden belge gönderen cihaz.",
                koken: "İngilizce"
            },
            {
                yabanci: "film",
                karsilik: "sinema yapıtı / hareketli görüntü",
                anlam: "Hareketli görüntülerden oluşan sanat eseri.",
                koken: "İngilizce"
            },
            {
                yabanci: "filtre",
                karsilik: "süzgeç / ayırıcı",
                anlam: "Sıvı veya havayı temizleyen, fotoğrafa efekt veren araç.",
                koken: "Fransızca"
            },
            {
                yabanci: "garaj",
                karsilik: "araç barınağı",
                anlam: "Motorlu taşıtların park edildiği kapalı alan.",
                koken: "Fransızca"
            },
            {
                yabanci: "global",
                karsilik: "küresel",
                anlam: "Tüm dünyayı kapsayan, evrensel.",
                koken: "İngilizce"
            },
            {
                yabanci: "happy hour",
                karsilik: "indirimli saatler",
                anlam: "Bar ve restoranlarda belirli saatlerde yapılan fiyat indirimi.",
                koken: "İngilizce"
            },
            {
                yabanci: "hedef",
                karsilik: "amaç / erek",
                anlam: "Ulaşılmak istenen sonuç, nişan alınan nokta.",
                koken: "Arapça"
            },
            {
                yabanci: "hikaye",
                karsilik: "öykü",
                anlam: "Gerçek veya kurgusal olayların anlatıldığı yazı türü.",
                koken: "Arapça"
            },
            {
                yabanci: "idea",
                karsilik: "düşünce / fikir",
                anlam: "Zihinde oluşan tasarım veya kavram.",
                koken: "İngilizce (Yunanca köken)"
            },
            {
                yabanci: "jenerasyon",
                karsilik: "kuşak / nesil",
                anlam: "Aynı dönemde doğmuş insan topluluğu.",
                koken: "Fransızca"
            },
            {
                yabanci: "jeton",
                karsilik: "sayısal para / marka",
                anlam: "Telefon, oyun makinesi gibi cihazlarda kullanılan madenî parça.",
                koken: "Fransızca"
            },
            {
                yabanci: "kamera",
                karsilik: "alıcı / görüntüleyici",
                anlam: "Görüntü kaydeden elektronik cihaz.",
                koken: "İngilizce"
            },
            {
                yabanci: "kampüs",
                karsilik: "yerleşke",
                anlam: "Üniversitenin tüm binalarının bulunduğu alan.",
                koken: "İngilizce"
            },
            {
                yabanci: "kariyer",
                karsilik: "iş yaşamı / meslek yolu",
                anlam: "Bir kişinin çalışma hayatı boyunca ilerlediği mesleki yol.",
                koken: "Fransızca"
            },
            {
                yabanci: "katalog",
                karsilik: "tanıtma listesi / ürün rehberi",
                anlam: "Ürünlerin resim ve bilgilerini içeren liste.",
                koken: "Fransızca"
            },
            {
                yabanci: "klima",
                karsilik: "iklimleme cihazı / hava düzenleyici",
                anlam: "Ortamın sıcaklık ve nemini ayarlayan sistem.",
                koken: "İtalyanca (clima)"
            },
            {
                yabanci: "kolonya",
                karsilik: "tür kokulu ispirto",
                anlam: "Ferahlatıcı özelliği olan alkollü sıvı.",
                koken: "İtalyanca (colonia)"
            },
            {
                yabanci: "konfor",
                karsilik: "rahatlık",
                anlam: "Yaşamı kolaylaştıran maddi rahatlık durumu.",
                koken: "Fransızca"
            },
            {
                yabanci: "konser",
                karsilik: "dinleti",
                anlam: "Canlı müzik performansı.",
                koken: "Fransızca"
            },
            {
                yabanci: "layout",
                karsilik: "yerleşim planı / sayfa düzeni",
                anlam: "Grafik veya web sayfasında elemanların yerleşim biçimi.",
                koken: "İngilizce"
            },
            {
                yabanci: "lider",
                karsilik: "önder",
                anlam: "Bir grubu yöneten, yol gösteren kişi.",
                koken: "İngilizce"
            },
            {
                yabanci: "logo",
                karsilik: "simge / belirteç",
                anlam: "Kurum veya markayı temsil eden grafik sembol.",
                koken: "İngilizce"
            },
            {
                yabanci: "manşet",
                karsilik: "başlık",
                anlam: "Gazetenin ilk sayfasında büyük harflerle yazılan haber başlığı.",
                koken: "Fransızca"
            },
            {
                yabanci: "medya",
                karsilik: "iletişim araçları",
                anlam: "Gazete, televizyon, internet gibi kitle iletişim organları.",
                koken: "İngilizce"
            },
            {
                yabanci: "mesaj",
                karsilik: "ileti",
                anlam: "Yazılı veya sözlü olarak gönderilen haber.",
                koken: "Fransızca"
            },
            {
                yabanci: "metre",
                karsilik: "uzunluk ölçüsü (100 cm)",
                anlam: "Uluslararası birim sisteminde temel uzunluk birimi.",
                koken: "Fransızca"
            },
            {
                yabanci: "mikrofon",
                karsilik: "ses alıcısı",
                anlam: "Sesi elektrik sinyaline çeviren cihaz.",
                koken: "Fransızca"
            },
            {
                yabanci: "montaj",
                karsilik: "kurgu / birleştirme",
                anlam: "Farklı parçaları bir araya getirerek bütün oluşturma.",
                koken: "Fransızca"
            },
            {
                yabanci: "noter",
                karsilik: "resmî belge düzenleyici",
                anlam: "Hukuki işlemleri onaylayan resmî görevli.",
                koken: "Fransızca"
            },
            {
                yabanci: "objektif",
                karsilik: "nesnel / tarafsız",
                anlam: "Kişisel duygulardan arınmış, tarafsız bakış açısı.",
                koken: "Fransızca"
            },
            {
                yabanci: "ofis",
                karsilik: "büro / iş yeri",
                anlam: "Büro işlerinin yürütüldüğü çalışma alanı.",
                koken: "İngilizce"
            },
            {
                yabanci: "opsiyon",
                karsilik: "seçenek",
                anlam: "Birden fazla alternatif arasından tercih hakkı.",
                koken: "Fransızca"
            },
            {
                yabanci: "organizasyon",
                karsilik: "düzenleme / kuruluş",
                anlam: "Etkinlik düzenleme veya kurumsal yapı.",
                koken: "Fransızca"
            },
            {
                yabanci: "paket",
                karsilik: "ambalaj / bohça",
                anlam: "Ürünleri sarmaya yarayan malzeme veya toplu hizmet.",
                koken: "Fransızca"
            },
            {
                yabanci: "panel",
                karsilik: "açık oturum / tartı",
                anlam: "Uzmanların izleyici önünde konuyu tartıştığı toplantı.",
                koken: "İngilizce"
            },
            {
                yabanci: "park",
                karsilik: "yeşil alan / bahçe",
                anlam: "Dinlenme ve gezi için düzenlenmiş açık alan.",
                koken: "Fransızca"
            },
            {
                yabanci: "parfüm",
                karsilik: "güzel koku / esans",
                anlam: "Hoş koku vermek için kullanılan sıvı.",
                koken: "Fransızca"
            },
            {
                yabanci: "partner",
                karsilik: "ortak / eş",
                anlam: "İş veya dans gibi etkinliklerde eşlik eden kişi.",
                koken: "İngilizce"
            },
            {
                yabanci: "performans",
                karsilik: "başarım / gösteri",
                anlam: "Bir işte gösterilen başarı düzeyi veya sahne gösterisi.",
                koken: "Fransızca"
            },
            {
                yabanci: "pilates",
                karsilik: "denge egzersizi",
                anlam: "Vücut dengesi ve esnekliğini artıran egzersiz sistemi.",
                koken: "Almanca (özel isim)"
            },
            {
                yabanci: "problem",
                karsilik: "sorun",
                anlam: "Çözülmesi gereken mesele, güçlük.",
                koken: "Fransızca"
            },
            {
                yabanci: "profesyonel",
                karsilik: "uzman / işinin erbabı",
                anlam: "Bir işi meslek edinmiş, deneyimli kişi.",
                koken: "Fransızca"
            },
            {
                yabanci: "proje",
                karsilik: "tasarı",
                anlam: "Belirli bir amaca ulaşmak için planlanmış çalışma.",
                koken: "Fransızca"
            },
            {
                yabanci: "reklam",
                karsilik: "tanıtım",
                anlam: "Bir ürün veya hizmeti duyurmak için yapılan çalışma.",
                koken: "Fransızca"
            },
            {
                yabanci: "restoran",
                karsilik: "aşevi / lokanta",
                anlam: "Yemek servisi yapılan ticari işletme.",
                koken: "Fransızca"
            },
            {
                yabanci: "robot",
                karsilik: "otomat / mekanik işçi",
                anlam: "Programlanabilir otomatik makine.",
                koken: "Çekçe (robota)"
            },
            {
                yabanci: "sansür",
                karsilik: "denetim / yasaklama",
                anlam: "Yayın içeriğine devlet veya kurum tarafından müdahale edilmesi.",
                koken: "Fransızca"
            },
            {
                yabanci: "seminer",
                karsilik: "bilgilendirme toplantısı",
                anlam: "Bir konuda bilgi vermek için düzenlenen toplantı.",
                koken: "Fransızca"
            },
            {
                yabanci: "show",
                karsilik: "gösteri",
                anlam: "Eğlence amaçlı sahne performansı.",
                koken: "İngilizce"
            },
            {
                yabanci: "site",
                karsilik: "web sitesi / internet sayfası",
                anlam: "İnternet üzerindeki içerik topluluğu.",
                koken: "İngilizce"
            },
            {
                yabanci: "spiker",
                karsilik: "sunucu",
                anlam: "Radyo veya televizyonda haberleri okuyan kişi.",
                koken: "İngilizce"
            },
            {
                yabanci: "stres",
                karsilik: "gerilim / sıkıntı",
                anlam: "Zorlayıcı durumların yarattığı ruhsal ve fiziksel gerginlik.",
                koken: "İngilizce"
            },
            {
                yabanci: "şampuan",
                karsilik: "saç yıkama sıvısı",
                anlam: "Saç temizliği için kullanılan sıvı deterjan.",
                koken: "Hintçe (champo) İngilizce üzerinden"
            },
            {
                yabanci: "şanzıman",
                karsilik: "vites kutusu",
                anlam: "Motor gücünü tekerleklere ileten dişli sistemi.",
                koken: "Fransızca"
            },
            {
                yabanci: "şef",
                karsilik: "baş / yönetici",
                anlam: "Mutfakta veya bir ekipte en yetkili kişi.",
                koken: "Fransızca"
            },
            {
                yabanci: "taksi",
                karsilik: "ücretli yolcu taşıtı",
                anlam: "Ücret karşılığı yolcu taşıyan ticari otomobil.",
                koken: "Fransızca (taxi)"
            },
            {
                yabanci: "teleskop",
                karsilik: "gökyüzü gözlem aracı / ırakgörür",
                anlam: "Uzaktaki cisimleri yakınlaştırarak gösteren optik alet.",
                koken: "Fransızca"
            },
            {
                yabanci: "televizyon",
                karsilik: "görüntülü yayın aygıtı",
                anlam: "Hareketli görüntü ve ses yayını yapan cihaz.",
                koken: "Fransızca"
            },
            {
                yabanci: "test",
                karsilik: "sınav / deneme",
                anlam: "Bilgi veya yeteneği ölçme aracı.",
                koken: "İngilizce"
            },
            {
                yabanci: "toast",
                karsilik: "kızarmış ekmek",
                anlam: "Kızartılmış veya ısıtılmış ekmek dilimi.",
                koken: "İngilizce"
            },
            {
                yabanci: "tost",
                karsilik: "kızarmış sandviç",
                anlam: "Arasına peynir vb. konulup ısıtılmış ekmek.",
                koken: "İngilizce (toast'tan)"
            },
            {
                yabanci: "trafik",
                karsilik: "araç akışı / ulaşım yoğunluğu",
                anlam: "Taşıtların yollardaki hareketi.",
                koken: "Fransızca"
            },
            {
                yabanci: "tren",
                karsilik: "demir yolu aracı / katar",
                anlam: "Ray üzerinde hareket eden vagon dizisi.",
                koken: "Fransızca"
            },
            {
                yabanci: "tuvalet",
                karsilik: "yüznumara / hela",
                anlam: "El yıkama ve ihtiyaç giderme bölümü.",
                koken: "Fransızca"
            },
            {
                yabanci: "üniversite",
                karsilik: "yüksek öğretim kurumu",
                anlam: "Akademik eğitim veren en üst düzey okul.",
                koken: "Fransızca"
            },
            {
                yabanci: "video",
                karsilik: "görüntülü kayıt",
                anlam: "Hareketli görüntülerin kaydedildiği ortam.",
                koken: "İngilizce"
            },
            {
                yabanci: "virüs",
                karsilik: "bulaşıcı hastalık etkeni / zararlı yazılım",
                anlam: "Canlı hücrelerde çoğalan mikroskobik organizma veya bilgisayar zararlısı.",
                koken: "Latince (İngilizce üzerinden)"
            },
            {
                yabanci: "vize",
                karsilik: "giriş izni",
                anlam: "Yabancı ülkeye giriş için pasaporta işlenen resmî izin.",
                koken: "Fransızca"
            },
            {
                yabanci: "yoga",
                karsilik: "ruh-beden egzersizi",
                anlam: "Kökeni Hindistan'a dayanan zihinsel ve fiziksel disiplin.",
                koken: "Sanskritçe (İngilizce üzerinden)"
            },
            {
                yabanci: "zoom",
                karsilik: "yakınlaştırma",
                anlam: "Kamera veya ekranda görüntüyü büyütme işlevi.",
                koken: "İngilizce"
            }
        ];

        // --- DOM Elementleri ---
        const searchInput = document.getElementById('searchInput');
        const searchBtn = document.getElementById('searchBtn');
        const randomBtn = document.getElementById('randomBtn');
        const resultsContainer = document.getElementById('resultsContainer');
        const toplamSayiSpan = document.getElementById('toplamSayi');
        const sonucSayisiSpan = document.getElementById('sonucSayisi');
        const filterSpans = document.querySelectorAll('.filter-hint span[data-filter]');

        let aktifFiltre = 'hepsi'; // hepsi, ingilizce, fransizca, italyanca, arapca, karsiligi-var

        // --- Yardımcı Fonksiyonlar ---
        function metniVurgula(metin, aranan) {
            if (!aranan || aranan.trim() === '') return metin;
            const regex = new RegExp(`(${aranan.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')})`, 'gi');
            return metin.replace(regex, '<span class="highlight">$1</span>');
        }

        function filtreleVeGoster(kelimelerListesi, aramaKelimesi = '') {
            let filtrelenmis = kelimelerListesi;

            // Önce filtre uygula
            if (aktifFiltre === 'ingilizce') {
                filtrelenmis = filtrelenmis.filter(k => k.koken.toLowerCase().includes('ingilizce'));
            } else if (aktifFiltre === 'fransizca') {
                filtrelenmis = filtrelenmis.filter(k => k.koken.toLowerCase().includes('fransızca'));
            } else if (aktifFiltre === 'italyanca') {
                filtrelenmis = filtrelenmis.filter(k => k.koken.toLowerCase().includes('italyanca'));
            } else if (aktifFiltre === 'arapca') {
                filtrelenmis = filtrelenmis.filter(k => k.koken.toLowerCase().includes('arapça'));
            } else if (aktifFiltre === 'karsiligi-var') {
                filtrelenmis = filtrelenmis.filter(k => k.karsilik && k.karsilik.trim() !== '' && !k.karsilik.toLowerCase().includes('yok'));
            }
            // 'hepsi' ise filtresiz devam

            // Arama kelimesine göre filtrele
            if (aramaKelimesi.trim() !== '') {
                const aranan = aramaKelimesi.trim().toLowerCase();
                filtrelenmis = filtrelenmis.filter(k =>
                    k.yabanci.toLowerCase().includes(aranan) ||
                    k.karsilik.toLowerCase().includes(aranan) ||
                    k.anlam.toLowerCase().includes(aranan) ||
                    k.koken.toLowerCase().includes(aranan)
                );
            }

            // Sonuçları göster
            resultsContainer.innerHTML = '';
            toplamSayiSpan.textContent = `Toplam: ${kelimeler.length} kelime`;
            sonucSayisiSpan.textContent = `Gösterilen: ${filtrelenmis.length} sonuç`;

            if (filtrelenmis.length === 0) {
                resultsContainer.innerHTML = '<div class="no-result">😔 Eşleşen kelime bulunamadı. Farklı bir arama deneyin.</div>';
                return;
            }

            filtrelenmis.forEach(kelime => {
                const kart = document.createElement('div');
                kart.className = 'kelime-karti';

                const vurguluYabanci = metniVurgula(kelime.yabanci, aramaKelimesi);
                const vurguluKarsilik = metniVurgula(kelime.karsilik, aramaKelimesi);
                const vurguluAnlam = metniVurgula(kelime.anlam, aramaKelimesi);

                kart.innerHTML = `
                    <div class="yabanci-kelime">${vurguluYabanci}</div>
                    <div class="turkce-karsilik">
                        ${vurguluKarsilik}
                        <span class="etiket">Türkçe karşılık</span>
                    </div>
                    <div class="anlam">${vurguluAnlam}</div>
                    <span class="koken">📌 Köken: ${kelime.koken}</span>
                `;

                resultsContainer.appendChild(kart);
            });
        }

        function rastgeleKelimeGetir() {
            const randomIndex = Math.floor(Math.random() * kelimeler.length);
            const kelime = kelimeler[randomIndex];
            searchInput.value = kelime.yabanci;
            filtreleVeGoster(kelimeler, kelime.yabanci);
            // Scroll to results
            resultsContainer.scrollIntoView({ behavior: 'smooth' });
        }

        // --- Event Listener'lar ---
        searchBtn.addEventListener('click', () => {
            const arama = searchInput.value;
            filtreleVeGoster(kelimeler, arama);
        });

        searchInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                const arama = searchInput.value;
                filtreleVeGoster(kelimeler, arama);
            }
        });

        // Anlık arama (input event)
        searchInput.addEventListener('input', (e) => {
            const arama = e.target.value;
            filtreleVeGoster(kelimeler, arama);
        });

        randomBtn.addEventListener('click', rastgeleKelimeGetir);

        // Filtre span'larına tıklama
        filterSpans.forEach(span => {
            span.addEventListener('click', function () {
                // Aktif sınıfı kaldır (stil için)
                filterSpans.forEach(s => s.style.background = '#ecf0f1');
                filterSpans.forEach(s => s.style.color = '#2c3e50');
                this.style.background = '#e74c3c';
                this.style.color = 'white';

                aktifFiltre = this.getAttribute('data-filter');
                const arama = searchInput.value;
                filtreleVeGoster(kelimeler, arama);
            });
        });

        // Sayfa ilk açıldığında birkaç örnek göster
        window.addEventListener('DOMContentLoaded', () => {
            // Rastgele 5 kelime göstererek hoş bir başlangıç yapalım
            const karistirilmis = [...kelimeler].sort(() => 0.5 - Math.random());
            const rastgele5 = karistirilmis.slice(0, 5);
            // Toplam sayıyı göster
            toplamSayiSpan.textContent = `Toplam: ${kelimeler.length} kelime`;
            sonucSayisiSpan.textContent = `Örnek: ${rastgele5.length} kelime gösteriliyor`;

            resultsContainer.innerHTML = '';
            rastgele5.forEach(kelime => {
                const kart = document.createElement('div');
                kart.className = 'kelime-karti';
                kart.innerHTML = `
                    <div class="yabanci-kelime">${kelime.yabanci}</div>
                    <div class="turkce-karsilik">
                        ${kelime.karsilik}
                        <span class="etiket">Türkçe karşılık</span>
                    </div>
                    <div class="anlam">${kelime.anlam}</div>
                    <span class="koken">📌 Köken: ${kelime.koken}</span>
                `;
                resultsContainer.appendChild(kart);
            });
            // Varsayılan filtre butonunun rengini ayarla
            document.querySelector('.filter-hint span[data-filter="hepsi"]').style.background = '#e74c3c';
            document.querySelector('.filter-hint span[data-filter="hepsi"]').style.color = 'white';
        });
    </script>
</body>
</html>
