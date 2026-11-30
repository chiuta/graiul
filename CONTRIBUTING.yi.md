# בײַטראָגן — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · **ייִדיש** · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

ווערסיע: 0.2.1 · לעצטע אַקטואַליזירונג: 2026-11-20

1. פֿאָרקט דעם רעפּאָזיטאָריע.
2. קאָפּירט `data/items/example.json` אין `data/items/` און רעדאַגירט עס.
3. לאָזט לויפֿן `python scripts/validate.py`.
4. עפֿנט אַ pull request — דאַטן־בײַטראָגן דאַרפֿן קיין פּראָגראַמירן נישט.

## כּללים

- איין איינטראָג = איין טעקע.
- ציטירט תּמיד אַ קוואַל.
- טראָגט בײַ נאָר מאַטעריאַל וואָס איר מעגט לעגאַל טיילן (קיין קאָפּירטער טעקסט אונטער קאָפּירעכט).
- זײַט גוט: זעט דעם פֿירונג־קאָדעקס.

## צוגעבן פֿאָלקלאָר צום אַרכיוו

1. עפֿנט די זײַט (`index.html`, אָדער https://graiul.chiuta.ro) און גייט צום טאַב „צולייגן“: קלײַבט דעם טיפּ, שרײַבט דעם טעקסט גענוי ווי ער ווערט געזאָגט (מיט זײַנע דיאַקריטיקס), גיט דעם שפּראַך־קאָד (`ro`, `hu`, `rom` …) און, אויב איר ווײַסט זיי, די געגנט און דעם קרײַז; אַ רעטעניש דאַרף איר `answer`, אַ באַשוואָרונג איר `purpose`. פּרטים: `docs/contributor-guide.md`.
2. גיט תּמיד דעם מקור: אַ בוך אָדער אַ וועב־זײַט (מיט איר אַדרעס), אָדער דער מענטש פֿון וועמען איר האָט געהערט דעם טעקסט. באַצייכנט אַן איינטראָג `sourced` נאָר ווען איר האָט עס קאָפּירט פֿון אַ פּובליקירטן מקור מיט אַ וועב־אַדרעס, און `reviewed` נאָר ווען אַן אַנדער מענטש ווי איר האָט עס באַשטעטיקט און געגעבן זײַן נאָמען.
3. פֿרעגט איידער איר פּובליקירט וואָס אַ מענטש האָט אײַך דערציילט: זאָגט אַז עס וועט ווערן פּובליקירט מיט זײַן מקור און אונטער וועלכער ליצענץ, און אַז ער מעג זאָגן ניין אָדער בעטן צו בלײַבן אָן נאָמען; נאָטירט דעמאָלט `collector` און `consent` (`informed`, אָדער `anonymised` ווען דער נאָמען ווערט פֿאַרהאַלטן). אַ באַשוואָרונג דאַרף תּמיד אַ הסכּמה און ווערט קיינמאָל נישט געוויזן ווי באַהאַנדלונג אָדער עצה (זעט `docs/collecting-guide.md`).
4. קאָפּירט נאָר וואָס איר מעגט: ווערק אין עפֿנטלעכן דאָמען מיט זייער ציטאַט, אײַער אייגענעם זאַמלונג, אָדער איינטראָגן פֿאַר וועלכע איר האָט דערלויבעניש; קיינמאָל נישט אַ מאָדערנע זאַמלונג גאַנץ.
5. דריקט „פּריפֿן“ (אידענטישע און זייער ענלעכע איינטראָגן ווערן געוויזן), דערנאָך „צולייגן צו מײַן רשימה“; חזרט פֿאַר יעדן איינטראָג, אָדער קלעפּט אײַן אַ רשימה אונטער „צולייגן פֿיל אויף אַ מאָל“.
6. אין טאַב „עקספּאָרט“ דריקט „אַראָפּלאָדן מײַנע איינטראָגן ווי אַ בײַטראָג־טעקע (JSON)“ און שיקט די טעקע אין אַן issue אָדער אַ pull request; אַן אָפּהאַלטער לאָזט לויפֿן `python scripts/import_bundle.py graiul-contribution-<date>.json` און דערנאָך `python scripts/validate.py`.
7. אויב איר וועלט בעסער טעקעס, קאָפּירט `data/items/example.json` צו `data/items/<lang>-<first words>.json` (די ערשטע ווערטער אָן דיאַקריטיקס: `ro-cine-se-aseamana-se-aduna.json`; אַ צווייטער איינטראָג מיט די זעלבע ערשטע ווערטער באַקומט `-2`), רעדאַגירט עס און לאָזט לויפֿן `python scripts/validate.py`.
