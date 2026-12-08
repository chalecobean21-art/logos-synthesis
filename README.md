<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Logos Synthesis: Decoding Ancient Texts &amp; Historical Order</title>
  <style>
    :root {
      --bg: #0b0f17;
      --panel: #131a28;
      --panel-2: #192234;
      --text: #eef2f7;
      --muted: #9aa7bd;
      --accent: #e6b85c;
      --accent-soft: rgba(230, 184, 92, 0.14);
      --border: rgba(255, 255, 255, 0.1);
      --ok: #58c498;
      --warn: #e58a6b;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      border-bottom: 1px solid var(--border);
      background: linear-gradient(180deg, rgba(230, 184, 92, 0.08), transparent);
      padding: 1.5rem 1rem;
    }

    .wrap {
      max-width: 1040px;
      margin: 0 auto;
    }

    .top-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .brand {
      font-weight: 700;
      letter-spacing: 0.04em;
      color: var(--accent);
      font-size: 0.95rem;
      text-transform: uppercase;
    }

    .lang-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .lang-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 0.35rem 0.7rem;
      font-size: 0.85rem;
      cursor: pointer;
    }

    .lang-btn.active {
      background: var(--accent);
      color: #111;
      font-weight: 700;
      border-color: var(--accent);
    }

    h1 {
      margin: 0 0 0.5rem;
      font-size: clamp(1.5rem, 3.5vw, 2.35rem);
      line-height: 1.2;
    }

    .subtitle {
      margin: 0;
      color: var(--muted);
      max-width: 72ch;
    }

    main {
      padding: 1.5rem 1rem 3rem;
    }

    section {
      margin-bottom: 2rem;
    }

    h2 {
      margin: 0 0 0.85rem;
      font-size: 1.35rem;
      border-left: 3px solid var(--accent);
      padding-left: 0.65rem;
    }

    html[dir="rtl"] h2 {
      border-left: none;
      border-right: 3px solid var(--accent);
      padding-left: 0;
      padding-right: 0.65rem;
    }

    .tabs {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
      margin-bottom: 1rem;
    }

    .tab-btn {
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 0.55rem 0.95rem;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.92rem;
    }

    .tab-btn.active {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: var(--accent);
      font-weight: 600;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.1rem;
    }

    .card h3 {
      margin: 0 0 0.4rem;
      font-size: 1.08rem;
      color: var(--accent);
    }

    .meta {
      font-size: 0.85rem;
      color: var(--ok);
      margin-bottom: 0.5rem;
      font-weight: 600;
    }

    .lexicon {
      margin-top: 0.75rem;
      padding-top: 0.65rem;
      border-top: 1px solid var(--border);
      font-size: 0.9rem;
      color: var(--muted);
    }

    .lexicon strong {
      color: var(--text);
    }

    .quiz-box {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.25rem;
    }

    .opt-btn {
      display: block;
      width: 100%;
      text-align: start;
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.7rem 0.9rem;
      margin-top: 0.5rem;
      cursor: pointer;
      font-size: 0.95rem;
    }

    .opt-btn:hover {
      border-color: var(--accent);
    }

    .feedback {
      margin-top: 0.85rem;
      padding: 0.75rem 0.9rem;
      border-radius: 8px;
      background: var(--accent-soft);
      color: var(--text);
      font-size: 0.92rem;
    }

    textarea {
      width: 100%;
      min-height: 95px;
      background: var(--panel);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.75rem;
      font-family: inherit;
      font-size: 0.95rem;
    }

    .action-row {
      display: flex;
      gap: 0.6rem;
      flex-wrap: wrap;
      margin-top: 0.6rem;
    }

    .primary-btn {
      background: var(--accent);
      color: #111;
      border: none;
      border-radius: 8px;
      padding: 0.6rem 1rem;
      font-weight: 700;
      cursor: pointer;
    }

    .note-item {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.75rem 0.9rem;
      margin-top: 0.6rem;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="top-bar">
        <div class="brand" id="brand-label">THE LOGOS SYNTHESIS</div>
        <div class="lang-bar" role="group" aria-label="Language selector">
          <button class="lang-btn active" data-lang="en">English</button>
          <button class="lang-btn" data-lang="es">Español</button>
          <button class="lang-btn" data-lang="el">Ελληνικά</button>
          <button class="lang-btn" data-lang="he">עברית</button>
        </div>
      </div>
      <h1 id="main-title">The Logos Synthesis: Decoding Ancient Texts &amp; Historical Order</h1>
      <p class="subtitle" id="main-subtitle">
        Every finding anchored to the Logos (דָּבָר / Λόγος), Scripture, original Hebrew and Greek terms, and historical empire patterns.
      </p>
    </div>
  </header>

  <main class="wrap">
    <section>
      <h2 id="lens-heading">Interpretive Lens</h2>
      <div class="tabs">
        <button class="tab-btn active" id="tab-logos" data-lens="logos">Anchored in the Logos</button>
        <button class="tab-btn" id="tab-autonomy" data-lens="autonomy">Unmoored Autonomy &amp; Self-Reference</button>
      </div>
      <div class="card" id="lens-panel"></div>
    </section>

    <section>
      <h2 id="artifacts-heading">Core Texts &amp; Logos Anchors</h2>
      <div class="grid" id="artifacts-grid"></div>
    </section>

    <section>
      <h2 id="quiz-heading">Framework Check</h2>
      <div class="quiz-box" id="quiz-container"></div>
    </section>

    <section>
      <h2 id="notes-heading">Study Notes</h2>
      <textarea id="note-input" placeholder="Add a reflection anchored to Scripture, Hebrew/Greek roots, or historical order..."></textarea>
      <div class="action-row">
        <button class="primary-btn" id="save-note-btn">Save Note</button>
      </div>
      <div id="notes-list"></div>
    </section>
  </main>

  <script>
    const DATA = {
      en: {
        dir: "ltr",
        brand: "THE LOGOS SYNTHESIS",
        title: "The Logos Synthesis: Decoding Ancient Texts & Historical Order",
        subtitle: "Every finding anchored to the Logos (דָּבָר / Λόγος), Scripture, original Hebrew and Greek terms, and historical empire patterns.",
        lensHeading: "Interpretive Lens",
        tabLogos: "Anchored in the Logos",
        tabAutonomy: "Unmoored Autonomy & Self-Reference",
        lensLogos: {
          title: "Objective Order Through the Logos",
          scripture: "John 1:1–5, 14 · Colossians 1:16–17 · Psalm 33:6",
          body: "Creation and historical accountability rest on the eternal Word (Logos). Ancient texts expose empires and corruption when human authority claims ultimate truth apart from God's word.",
          lexicon: "Λόγος (Logos, word/reason/order) · דָּבָר (Davar, word/deed/matter)"
        },
        lensAutonomy: {
          title: "Self-Referential Distortion",
          scripture: "Romans 1:21–25 · Proverbs 14:12",
          body: "When humanity detaches spiritual meaning from the Logos, symbols become mirrors of self-interest and empire—making things 'special' for status while erasing objective accountability.",
          lexicon: "Μάταιος (Mataios, futile/empty) · הֶבֶל (Hevel, vapor/emptiness)"
        },
        artifactsHeading: "Core Texts & Logos Anchors",
        artifacts: [
          {
            title: "Copper Scroll",
            scripture: "Jeremiah 32:14 · Matthew 6:19–21",
            summary: "Treasure inventories test faithful stewardship: earthly hoards fade, whereas obedience to the true Word endures.",
            lexicon: "אֹצָר (Otzar, treasury/storehouse) · Θησαυρός (Thesauros, treasure)"
          },
          {
            title: "Voynich Manuscript",
            scripture: "Proverbs 8:22–31 · 1 Corinthians 1:19–20",
            summary: "Unresolved cipher patterns illustrate how human projection can invent elaborate systems around what it cannot anchor in true wisdom.",
            lexicon: "חָכְמָה (Chokhmah, wisdom) · Σοφία (Sophia, wisdom)"
          },
          {
            title: "Book of Enoch & Prophetic Witness",
            scripture: "Jude 14–15 · Daniel 2:34–45 · Revelation 19:11–16",
            summary: "Rather than literal fantasy monsters, corrupting power and imperial pride are judged against the faithful Word and enduring kingdom.",
            lexicon: "מַלְכוּת (Malkhut, kingdom/rule) · Λόγος τοῦ Θεοῦ (Logos tou Theou, Word of God)"
          }
        ],
        quizHeading: "Framework Check",
        question: "What is the central diagnostic shift across these texts when anchored in the Logos?",
        options: [
          "Reading ancient writings as literal monster tales disconnected from history",
          "Recognizing them as critiques of human distortion and empire measured against objective truth in the Logos",
          "Treating every symbolic text as a private human self-reference with no external standard"
        ],
        correctIndex: 1,
        feedbackOk: "Confirmed: Anchoring in the Logos (John 1:1, Revelation 19:13) treats these texts as diagnoses of human pride, distortion, and empire against objective divine order.",
        feedbackErr: "Re-check the framework: anchoring in the Logos measures human distortion and empire against objective truth rather than literal monster tales or pure self-reference.",
        notesHeading: "Study Notes",
        notePlaceholder: "Add a reflection anchored to Scripture, Hebrew/Greek roots, or historical order...",
        saveNote: "Save Note"
      },
      es: {
        dir: "ltr",
        brand: "LA SÍNTESIS DEL LOGOS",
        title: "La Síntesis del Logos: Decodificando Textos Antiguos y Orden Histórico",
        subtitle: "Cada hallazgo anclado en el Logos (דָּבָר / Λόγος), la Escritura, términos originales hebreos y griegos, y patrones históricos de imperios.",
        lensHeading: "Lente Interpretativa",
        tabLogos: "Anclado en el Logos",
        tabAutonomy: "Autonomía Desvinculada y Autorreferencia",
        lensLogos: {
          title: "Orden Objetivo mediante el Logos",
          scripture: "Juan 1:1–5, 14 · Colosenses 1:16–17 · Salmo 33:6",
          body: "La creación y la responsabilidad histórica descansan en la Palabra eterna (Logos). Los textos antiguos exponen los imperios y la corrupción cuando la autoridad humana reclama verdad absoluta separada de la palabra de Dios.",
          lexicon: "Λόγος (Logos, palabra/razón/orden) · דָּבָר (Davar, palabra/hecho/asunto)"
        },
        lensAutonomy: {
          title: "Distorsión Autorreferencial",
          scripture: "Romanos 1:21–25 · Proverbios 14:12",
          body: "Cuando la humanidad separa el sentido espiritual del Logos, los símbolos se vuelven espejos del interés propio y del imperio.",
          lexicon: "Μάταιος (Mataios, vano/vacío) · הֶבֶל (Hevel, aliento/vanidad)"
        },
        artifactsHeading: "Textos Clave y Anclas del Logos",
        artifacts: [
          {
            title: "Rollo de Cobre",
            scripture: "Jeremías 32:14 · Mateo 6:19–21",
            summary: "Los inventarios de tesoros prueban la mayordomía fiel: lo terrenal pasa, pero la fidelidad a la Palabra permanece.",
            lexicon: "אֹצָר (Otzar, tesoro/depósito) · Θησαυρός (Thesauros, tesoro)"
          },
          {
            title: "Manuscrito Voynich",
            scripture: "Proverbios 8:22–31 · 1 Corintios 1:19–20",
            summary: "Los patrones sin resolver muestran cómo la proyección humana construye sistemas complejos cuando no se ancla en la sabiduría verdadera.",
            lexicon: "חָכְמָה (Chokhmah, sabiduría) · Σοφία (Sophia, sabiduría)"
          },
          {
            title: "Libro de Enoc y Testimonio Profético",
            scripture: "Judas 14–15 · Daniel 2:34–45 · Apocalipsis 19:11–16",
            summary: "Más que monstruos literales, el orgullo imperial y la corrupción son juzgados frente a la Palabra fiel.",
            lexicon: "מַלְכוּת (Malkhut, reino/gobierno) · Λόγος τοῦ Θεοῦ (Logos tou Theou, Palabra de Dios)"
          }
        ],
        quizHeading: "Verificación del Marco",
        question: "¿Cuál es el cambio diagnóstico central al anclar estos textos en el Logos?",
        options: [
          "Leerlos como relatos literales de monstruos sin relación histórica",
          "Reconocerlos como diagnósticos de la distorsión humana y el imperio frente a la verdad objetiva del Logos",
          "Tratar todo símbolo como simple autorreferencia humana sin norma externa"
        ],
        correctIndex: 1,
        feedbackOk: "Correcto: Anclar en el Logos (Juan 1:1, Apocalipsis 19:13) lee estos textos como diagnósticos del orgullo humano y el imperio frente al orden objetivo de Dios.",
        feedbackErr: "Revisa el marco: anclar en el Logos evalúa la distorsión humana y el imperio frente a la verdad objetiva.",
        notesHeading: "Notas de Estudio",
        notePlaceholder: "Agrega una reflexión anclada en la Escritura, raíces hebreas/griegas o historia...",
        saveNote: "Guardar Nota"
      },
      el: {
        dir: "ltr",
        brand: "Η ΣΥΝΘΕΣΗ ΤΟΥ ΛΟΓΟΥ",
        title: "Η Σύνθεση του Λόγου: Αποκωδικοποίηση Αρχαίων Κειμένων & Ιστορικής Τάξης",
        subtitle: "Κάθε εύρημα θεμελιωμένο στον Λόγο (דָּבָר / Λόγος), στη Γραφή, στους εβραϊκούς/ελληνικούς όρους και στην ιστορία των αυτοκρατοριών.",
        lensHeading: "Ερμηνευτικός Φακός",
        tabLogos: "Θεμελιωμένο στον Λόγο",
        tabAutonomy: "Αυτονομία & Αυτοαναφορικότητα",
        lensLogos: {
          title: "Αντικειμενική Τάξη διά του Λόγου",
          scripture: "Ιωάννης 1:1–5, 14 · Κολοσσαείς 1:16–17 · Ψαλμός 33:6",
          body: "Η κτίση και η ιστορική ευθύνη στηρίζονται στον αιώνιο Λόγο. Τα αρχαία κείμενα ελέγχουν την ανθρώπινη έπαρση και τις αυτοκρατορίες όταν αποκόπτονται από τον λόγο του Θεού.",
          lexicon: "Λόγος (λόγος/τάξη) · דָּבָר (Νταβάρ, λόγος/έργο)"
        },
        lensAutonomy: {
          title: "Αυτοαναφορική Διαστρέβλωση",
          scripture: "Ρωμαίους 1:21–25 · Παροιμίες 14:12",
          body: "Όταν η πνευματικότητα αποκόπτεται από τον Λόγο, τα σύμβολα γίνονται καθρέφτης του εγώ και της εξουσίας.",
          lexicon: "Μάταιος (μάταιος/κενός) · הֶבֶל (Χέβελ, ατμός/ματαιότητα)"
        },
        artifactsHeading: "Βασικά Κείμενα & Άγκυρες του Λόγου",
        artifacts: [
          {
            title: "Χάλκινος Κύλινδρος",
            scripture: "Ιερεμίας 32:14 · Ματθαίος 6:19–21",
            summary: "Οι κατάλογοι θησαυρών δοκιμάζουν τη διαχείριση: τα επίγεια φθείρονται, ενώ ο Λόγος μένει.",
            lexicon: "אֹצָר (Οτσάρ, θησαυροφυλάκιο) · Θησαυρός (θησαυρός)"
          },
          {
            title: "Χειρόγραφο Βόινιτς",
            scripture: "Παροιμίες 8:22–31 · Α΄ Κορινθίους 1:19–20",
            summary: "Ανεπίλυτα μοτίβα δείχνουν πώς η ανθρώπινη προβολή χτίζει περίπλοκα σχήματα χωρίς αληθινή σοφία.",
            lexicon: "חָכְמָה (Χοχμά, σοφία) · Σοφία (σοφία)"
          },
          {
            title: "Βιβλίο του Ενώχ & Προφητική Μαρτυρία",
            scripture: "Ιούδα 14–15 · Δανιήλ 2:34–45 · Αποκάλυψη 19:11–16",
            summary: "Αντί για κυριολεκτικά τέρατα, η διαφθορά και η αυτοκρατορική ύβρις κρίνονται απέναντι στον πιστό Λόγο.",
            lexicon: "מַלְכוּת (Μαλχούτ, βασιλεία) · Λόγος τοῦ Θεοῦ"
          }
        ],
        quizHeading: "Έλεγχος Πλαισίου",
        question: "Ποια είναι η κεντρική μετατόπιση όταν τα κείμενα αυτά ερμηνεύονται μέσω του Λόγου;",
        options: [
          "Κυριολεκτική ανάγνωση ως ιστορίες τεράτων εκτός ιστορίας",
          "Ανάγνωσή τους ως έλεγχος της ανθρώπινης διαστρέβλωσης και των αυτοκρατοριών απέναντι στην αλήθεια του Λόγου",
          "Θεώρηση κάθε συμβόλου ως απλής αυτοαναφοράς χωρίς αντικειμενικό μέτρο"
        ],
        correctIndex: 1,
        feedbackOk: "Σωστά: Ο Λόγος (Ιωάννης 1:1, Αποκάλυψη 19:13) αποκαλύπτει την αυτοκρατορική ύβρη και τη διαστρέβλωση απέναντι στην αντικειμενική αλήθεια.",
        feedbackErr: "Ξαναδείτε το πλαίσιο: ο Λόγος μετρά την ανθρώπινη διαστρέβλωση απέναντι στην αντικειμενική αλήθεια.",
        notesHeading: "Σημειώσεις Μελέτης",
        notePlaceholder: "Προσθέστε μια σημείωση με αναφορά στη Γραφή, εβραϊκούς/ελληνικούς όρους ή ιστορία...",
        saveNote: "Αποθήκευση Σημείωσης"
      },
      he: {
        dir: "rtl",
        brand: "סִנְתֶּזַת הַלּוֹגוֹס / הַדָּבָר",
        title: "סינתזת הלוגוס: פענוח כתבים עתיקים וסדר היסטורי",
        subtitle: "כל ממצא מעוגן בדבר ובלוגוס (דָּבָר / Λόγος), בכתבי הקודש, במונחים המקוריים ובדפוסי אימפריה בהיסטוריה.",
        lensHeading: "עדשה פרשנית",
        tabLogos: "מעוגן בלוגוס ובדבר",
        tabAutonomy: "אוטונומיה מנותקת והתייחסות עצמית",
        lensLogos: {
          title: "סדר אובייקטיבי דרך הדבר והלוגוס",
          scripture: "יוחנן א׳ 1–5, 14 · קולוסים א׳ 16–17 · תהלים ל״ג 6",
          body: "הבריאה והאחריות ההיסטורית נשענות על דבר ה׳ והלוגוס. כתבים עתיקים חושפים שחיתות ואימפריה כאשר סמכות אנושית מתנתקת מן האמת.",
          lexicon: "דָּבָר (מילה/מעשה/עניין) · Λόγος (דבר/סדר)"
        },
        lensAutonomy: {
          title: "עיוות של התייחסות עצמית",
          scripture: "רומים א׳ 21–25 · משלי י״ד 12",
          body: "כאשר משמעות רוחנית מתנתקת מן הלוגוס, סמלים הופכים למראה של אינטרס עצמי וכוח.",
          lexicon: "הֶבֶל (אדים/ריקנות) · Μάταιος (ריק/שווא)"
        },
        artifactsHeading: "כתבים מרכזיים ועוגני הלוגוס",
        artifacts: [
          {
            title: "מגילת הנחושת",
            scripture: "ירמיהו ל״ב 14 · מתי ו׳ 19–21",
            summary: "רשימות אוצרות בוחנות נאמנות ואחריות: אוצרות הארץ חולפים, ודבר האמת עומד.",
            lexicon: "אֹצָר (אוצר/מאגר) · Θησαυρός (אוצר)"
          },
          {
            title: "כתב היד וויניץ׳",
            scripture: "משלי ח׳ 22–31 · קורינתים א׳ א׳ 19–20",
            summary: "דפוסים לא מפוענחים מראים כיצד השלכה אנושית בונה מערכות מורכבות ללא עיגון בחוכמה אמיתית.",
            lexicon: "חָכְמָה (חוכמה) · Σοφία (חוכמה)"
          },
          {
            title: "ספר חנוך ועדות נבואית",
            scripture: "יהודה 14–15 · דניאל ב׳ 34–45 · התגלות י״ט 11–16",
            summary: "במקום מפלצות מילוליות, גאוות אימפריה ושחיתות נשפטות מול הדבר הנאמן.",
            lexicon: "מַלְכוּת (מלכות/שלטון) · Λόγος τοῦ Θεοῦ (דבר אלוהים)"
          }
        ],
        quizHeading: "בדיקת המסגרת",
        question: "מהו השינוי המרכזי כאשר קוראים כתבים אלו מתוך עיגון בלוגוס?",
        options: [
          "קריאתם כסיפורי מפלצות מילוליים ללא זיקה להיסטוריה",
          "הבנתם כביקורת על עיוות אנושי ואימפריה מול אמת אובייקטיבית בלוגוס",
          "התייחסות לכל סמל כהתייחסות עצמית בלבד ללא אמת חיצונית"
        ],
        correctIndex: 1,
        feedbackOk: "נכון: עיגון בלוגוס (יוחנן א׳ 1, התגלות י״ט 13) בוחן שחיתות ואימפריה מול אמת אובייקטיבית.",
        feedbackErr: "בדוק שוב את המסגרת: הלוגוס בוחן עיוות אנושי ואימפריה מול אמת אובייקטיבית.",
        notesHeading: "הערות לימוד",
        notePlaceholder: "הוסף תובנה המעוגנת בכתובים, מונחים מקוריים או היסטוריה...",
        saveNote: "שמור הערה"
      }
    };

    let currentLang = "en";
    let currentLens = "logos";
    let notes = [];

    function render() {
      const pack = DATA[currentLang];
      document.documentElement.lang = currentLang;
      document.documentElement.dir = pack.dir;

      document.getElementById("brand-label").textContent = pack.brand;
      document.getElementById("main-title").textContent = pack.title;
      document.getElementById("main-subtitle").textContent = pack.subtitle;
      document.getElementById("lens-heading").textContent = pack.lensHeading;
      document.getElementById("tab-logos").textContent = pack.tabLogos;
      document.getElementById("tab-autonomy").textContent = pack.tabAutonomy;
      document.getElementById("artifacts-heading").textContent = pack.artifactsHeading;
      document.getElementById("quiz-heading").textContent = pack.quizHeading;
      document.getElementById("notes-heading").textContent = pack.notesHeading;
      document.getElementById("note-input").placeholder = pack.notePlaceholder;
      document.getElementById("save-note-btn").textContent = pack.saveNote;

      document.getElementById("tab-logos").classList.toggle("active", currentLens === "logos");
      document.getElementById("tab-autonomy").classList.toggle("active", currentLens === "autonomy");

      const lensData = currentLens === "logos" ? pack.lensLogos : pack.lensAutonomy;
      document.getElementById("lens-panel").innerHTML = `
        <h3>${lensData.title}</h3>
        <div class="meta">${lensData.scripture}</div>
        <p>${lensData.body}</p>
        <div class="lexicon"><strong>Lexicon / Roots:</strong> ${lensData.lexicon}</div>
      `;

      const grid = document.getElementById("artifacts-grid");
      grid.innerHTML = pack.artifacts.map(item => `
        <article class="card">
          <h3>${item.title}</h3>
          <div class="meta">${item.scripture}</div>
          <p>${item.summary}</p>
          <div class="lexicon"><strong>Lexicon / Roots:</strong> ${item.lexicon}</div>
        </article>
      `).join("");

      const quiz = document.getElementById("quiz-container");
      quiz.innerHTML = `
        <p><strong>${pack.question}</strong></p>
        ${pack.options.map((opt, idx) => `
          <button class="opt-btn" data-opt="${idx}">${opt}</button>
        `).join("")}
        <div id="quiz-feedback"></div>
      `;

      quiz.querySelectorAll(".opt-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const picked = Number(btn.getAttribute("data-opt"));
          const fb = document.getElementById("quiz-feedback");
          fb.className = "feedback";
          fb.textContent = picked === pack.correctIndex ? pack.feedbackOk : pack.feedbackErr;
        });
      });

      renderNotes();
    }

    function renderNotes() {
      const list = document.getElementById("notes-list");
      list.innerHTML = notes.map(n => `<div class="note-item">${n}</div>`).join("");
    }

    document.querySelectorAll(".lang-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        currentLang = btn.getAttribute("data-lang");
        document.querySelectorAll(".lang-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        render();
      });
    });

    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        currentLens = btn.getAttribute("data-lens");
        render();
      });
    });

    document.getElementById("save-note-btn").addEventListener("click", () => {
      const input = document.getElementById("note-input");
      const val = input.value.trim();
      if (!val) return;
      notes.unshift(val);
      input.value = "";
      renderNotes();
    });

    render();
  </script>
</body>
</html>