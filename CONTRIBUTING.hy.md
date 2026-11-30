# Մասնակցություն — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · **Հայերեն** · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Տարբերակ. 0.2.1 · Վերջին թարմացում. 2026-11-20

1. Fork արեք այս պահոցը։
2. Պատճենեք `data/items/example.json`-ը `data/items/`-ի մեջ և խմբագրեք այն։
3. Գործարկեք `python scripts/validate.py`։
4. Բացեք pull request. տվյալների ներդրումները ծրագրավորում չեն պահանջում։

## Կանոններ

- Մեկ գրառում = մեկ ֆայլ։
- Միշտ նշեք աղբյուր։
- Ներդրեք միայն այն նյութը, որը կարող եք օրինական կերպով կիսել (առանց պատճենված հեղինակային իրավունքով պաշտպանված տեքստի)։
- Եղեք բարի. տես Վարքագծի կանոնագիրքը։

## Folklore-ի ավելացումը արխիվ

1. Բացեք էջը (`index.html` կամ https://graiul.chiuta.ro) և գնացեք «Ավելացնել» ներդիր. ընտրեք տեսակը, գրեք տեքստը ճիշտ այնպես, ինչպես ասվում է (դիակրիտիկներով), նշեք լեզվի կոդը (`ro`, `hu`, `rom` …) և, եթե գիտեք, տարածաշրջանը և գավառը (county). հանելուկը պահանջում է իր `answer`-ը, հմայությունը՝ իր `purpose`-ը։ Մանրամասներ՝ `docs/contributor-guide.md`։
2. Միշտ նշեք աղբյուրը. գիրք կամ վեբ էջ (հասցեով), կամ մարդը, որից լսել եք տեքստը։ Գրառումը նշեք `sourced` միայն եթե այն պատճենել եք վեբ հասցեով հրապարակված աղբյուրից, և `reviewed` միայն եթե ձեզնից բացի մեկ այլ մարդ այն հաստատել է և տվել իր անունը։
3. Նախքան հրապարակելը հարցրեք այն, ինչ մարդն ասել է ձեզ. ասեք, որ այն կհրապարակվի իր աղբյուրով և որ արտոնագրով, և որ նա կարող է ասել «ոչ» կամ խնդրել մնալ անանուն. ապա նշեք `collector` և `consent` (`informed` կամ `anonymised`, երբ անունը թաքցված է)։ Հմայությունը միշտ պահանջում է համաձայնություն և երբեք չի ներկայացվում որպես բուժում կամ խորհուրդ (տես `docs/collecting-guide.md`)։
4. Պատճենեք միայն այն, ինչ թույլատրված է. հանրային սեփականություն հանդիսացող գործեր՝ իրենց մեջբերմամբ, ձեր սեփական հավաքածուն կամ գրառումներ, որոնց համար թույլտվություն ունեք. երբեք ժամանակակից հավաքածուն ամբողջությամբ։
5. Սեղմեք «Ստուգել» (ցուցադրվում են միանման և շատ նման գրառումները), ապա «Ավելացնել իմ ցանկին». կրկնեք յուրաքանչյուր գրառման համար, կամ տեղադրեք ցանկ «Ավելացնել շատերը միանգամից» բաժնում։
6. «Արտահանում» ներդիրում սեղմեք «Ներբեռնել իմ գրառումները որպես ներդրման ֆայլ (JSON)» և ուղարկեք ֆայլը issue-ով կամ pull request-ով. պահպանողը գործարկում է `python scripts/import_bundle.py graiul-contribution-<date>.json` և ապա `python scripts/validate.py`։
7. Եթե նախընտրում եք ֆայլեր, պատճենեք `data/items/example.json`-ը `data/items/<lang>-<first words>.json`-ի մեջ (առաջին բառերը առանց դիակրիտիկների՝ `ro-cine-se-aseamana-se-aduna.json`. նույն առաջին բառերով երկրորդ գրառումը ստանում է `-2`), խմբագրեք այն և գործարկեք `python scripts/validate.py`։
