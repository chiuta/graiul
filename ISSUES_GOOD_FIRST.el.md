# Πρώτα εύκολα issues

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · **Ελληνικά** · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Προσθέστε παροιμίες από τη δική σας περιοχή με συμπληρωμένα τα `region` και `county` και μια πηγή για καθεμία (από δημοσιευμένο έργο, ή από πρόσωπο που συναίνεσε: τότε και `collector` και `consent`)
- [ ] Προσθέστε αινίγματα (ghicitori) με το `answer` τους, από δημοσιευμένη πηγή ή πηγή του δημόσιου τομέα
- [ ] Προσθέστε ξόρκια (descântece) με `purpose`, `collector` και `consent`, μόνο με τη συνειδητή συναίνεση του φορέα και ποτέ ως ιατρική συμβουλή
- [ ] Προσθέστε παραδοσιακά κάλαντα ή κάλαντα του δημόσιου τομέα (colinde) με την πηγή τους
- [ ] Προσθέστε καταχωρίσεις Ούγγρων στη Ρουμανία (`lang: hu`, περιοχή Transilvania) από παρατιθέμενη πηγή
- [ ] Προσθέστε γαλλικές μεταφράσεις (`translations.fr`) στις παροιμίες που υπάρχουν ήδη στο αρχείο, αν γράφετε γαλλικά
- [ ] Ζητήστε από έναν λαογράφο ή φυσικούς ομιλητές να ελέγξουν τις 10 αρχικές παροιμίες και να ορίσουν `status: reviewed` με `reviewed_by`
- [ ] Ζητήστε από φυσικούς ομιλητές να ελέγξουν τα κείμενα της διεπαφής στο `src/i18n.mjs` (γαλλικά, ιταλικά, ισπανικά, πορτογαλικά, γερμανικά, ουγγρικά)· γράφτηκαν με βοηθό AI
- [ ] Αντικαταστήστε το διάγραμμα πλακιδίων του χάρτη με πραγματικό χάρτη σχεδιασμένο από τοπικό GeoJSON δημόσιου τομέα των κομητειών, διατηρώντας εναλλακτικό κείμενο και το φίλτρο κομητείας
- [ ] Κάντε τον εντοπισμό διπλοτύπων να αναγνωρίζει δύο παροιμίες που λένε το ίδιο πράγμα με διαφορετικές λέξεις (για παράδειγμα μέσω των μεταφράσεών τους), με δοκιμές

Δημιουργήστε τα όλα στο GitHub με το `scripts/create_issues.sh` (χρειάζεται το CLI `gh`).
