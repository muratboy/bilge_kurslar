# Bilge Sample Course Collection

[Türkçe](README.md) · **English**

This repository contains **English** and **Turkish** starter courses and course bundles that can be opened and played directly in the **Bilge** learning app. The courses showcase all 12 interactive exercise types supported by the app (multiple choice, multi-select, true/false, fill-in-the-blank, short typed answer, numeric problem, matching, ordering, building sentences/formulas, grouping, flashcards, and info cards), alongside charts, formula rendering, and text-to-speech audio for language learning.

## Courses

### English Courses (`language: en`)

| Emoji | Course Title | File | Size | Summary |
| :---: | :--- | :--- | :--- | :--- |
| 🐍 | **Python Programming** | [`python-programming.bilge.json`](python-programming.bilge.json) | 5 units · 20 lessons · 220 steps | From variables and loops to lists, dictionaries, and functions: learn Python step by step and think like a coder. |
| 🗣️ | **Everyday Turkish** | [`everyday-turkish.bilge.json`](everyday-turkish.bilge.json) | 5 units · 20 lessons · 220 steps | From greetings and tea orders to directions and shopping: practice practical Turkish by listening and building sentences (`sayLang: tr`). |
| 💰 | **Economics and Personal Finance** | [`economics-and-personal-finance.bilge.json`](economics-and-personal-finance.bilge.json) | 5 units · 20 lessons · 220 steps | From opportunity cost and budgeting to inflation and compound returns: manage money and economic choices with real numbers and charts. |

### Turkish Courses (`language: tr`)

| Emoji | Course Title | File | Size | Summary |
| :---: | :--- | :--- | :--- | :--- |
| 🐍 | **Python Programming** (`Python ile Programlama`) | [`python-ile-programlama.bilge.json`](python-ile-programlama.bilge.json) | 5 units · 15 lessons · 120 steps | From variables to functions: learn to write code step by step and think algorithmically. |
| 🗣️ | **Everyday English** (`Günlük İngilizce`) | [`gunluk-ingilizce.bilge.json`](gunluk-ingilizce.bilge.json) | 5 units · 15 lessons · 120 steps | From greetings to ordering and asking for directions: practice by listening and building phrases (`sayLang: en`). |
| 🏛️ | **Ancient Civilizations** (`Antik Uygarlıklar`) | [`antik-uygarliklar.bilge.json`](antik-uygarliklar.bilge.json) | 5 units · 15 lessons · 120 steps | From Göbeklitepe to Rome: explore humanity’s earliest cities, writing systems, and inventions. |
| 🎵 | **The Language of Music: Notes, Rhythm, and Harmony** (`Müziğin Dili: Nota, Ritim ve Armoni`) | [`muzik-teorisi.bilge.json`](muzik-teorisi.bilge.json) | 5 units · 15 lessons · 120 steps | From sound waves to musical notation, rhythm math to chords: learn the core structure of music. |
| ⚡ | **Physics of Everyday Life** (`Günlük Hayatın Fiziği`) | [`gunluk-hayatin-fizigi.bilge.json`](gunluk-hayatin-fizigi.bilge.json) | 5 units · 15 lessons · 120 steps | From bicycles to kettles, wall outlets to rainbows: discover the laws of nature around you with formulas and charts. |
| 💰 | **Economics and Personal Finance** (`Ekonomi ve Kişisel Finans`) | [`ekonomi-ve-finans.bilge.json`](ekonomi-ve-finans.bilge.json) | 5 units · 15 lessons · 120 steps | From opportunity cost to inflation, budgeting to compound returns: manage money and economic choices with numbers. |
| 🧠 | **Brain, Memory, and Decision Making** (`Beyin, Hafıza ve Karar Verme`) | [`zihin-ve-psikoloji.bilge.json`](zihin-ve-psikoloji.bilge.json) | 5 units · 15 lessons · 120 steps | From perception traps to the forgetting curve, dual-process thinking to habit loops: discover how your mind works. |
| 🌿 | **Earth’s Balance: Ecology and Climate** (`Dünya’nın Dengesi: Ekoloji ve İklim`) | [`ekoloji-ve-iklim.bilge.json`](ekoloji-ve-iklim.bilge.json) | 5 units · 15 lessons · 120 steps | From food pyramids to the carbon cycle, biodiversity to the greenhouse effect: explore our planet’s vital balance. |
| 🍳 | **Kitchen Science: The Chemistry of Cooking** (`Mutfak Bilimi: Pişirmenin Kimyası`) | [`mutfak-kimyasi.bilge.json`](mutfak-kimyasi.bilge.json) | 5 units · 15 lessons · 120 steps | From boiling points to the Maillard reaction, fermentation to emulsions: uncover the science behind kitchen flavors. |
| 🧭 | **Critical Thinking and Logic** (`Eleştirel Düşünme ve Mantık`) | [`mantik-ve-safsatalar.bilge.json`](mantik-ve-safsatalar.bilge.json) | 5 units · 15 lessons · 120 steps | From building arguments to spotting logical fallacies, correlation to weighing evidence: the art of sound reasoning. |
| 🎲 | **Probability: The Mathematics of Chance** (`Olasılık: Şansın Matematiği`) | [`olasilik-sansin-matematigi.bilge.json`](olasilik-sansin-matematigi.bilge.json) | 5 units · 20 lessons · 224 steps | From dice and lotteries to weather forecasts and test results: learn to turn chance into numbers. |
| 🦴 | **The Human Body** (`İnsan Vücudu` · *3-course bundle*) | [`insan-vucudu.bilge-paket.json`](insan-vucudu.bilge-paket.json) | 3 courses · 12 units · 36 lessons · 288 steps | From cells to immunity across three courses: *Movement and Circulation*, *Energy and Balance*, *Control and Defense*. |

## How to Open in Bilge

1. **Add from file:** Download any `.bilge.json` or `.bilge-paket.json` file to your device and follow **Create a course › Add output › Choose file** in Bilge (or open it directly with Bilge from your file manager).
2. **Add from link:** In Bilge, go to **Create a course › Add output › From link**, paste the file URL (for example a GitHub file URL), and tap **Check and add**.
3. **Add via JSON:** Copy the file contents and import them with **Paste**.

## Create Your Own Course (Course Template)

To generate your own course on any topic, use the ready-made prompt templates here:

- **Türkçe:** [`KURS-KALIBI.md`](KURS-KALIBI.md)
- **English:** [`COURSE-TEMPLATE.md`](COURSE-TEMPLATE.md)

1. Copy the template in your preferred language.
2. Replace `[KONUYU BURAYA YAZ]` / `[WRITE THE TOPIC HERE]` with your topic (and adjust level, language, or size if you like).
3. Import the generated JSON output in Bilge under **Create a course › Add output**.
