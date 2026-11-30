# Συνεισφορά — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · **Ελληνικά** · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Έκδοση: 0.2.1 · Τελευταία ενημέρωση: 2026-11-20

1. Κάντε fork αυτό το αποθετήριο.
2. Αντιγράψτε το `data/items/example.json` στο `data/items/` και επεξεργαστείτε το.
3. Εκτελέστε `python scripts/validate.py`.
4. Ανοίξτε ένα pull request — οι συνεισφορές δεδομένων δεν απαιτούν προγραμματισμό.

## Κανόνες

- Μία καταχώριση = ένα αρχείο.
- Να παραθέτετε πάντα πηγή.
- Συνεισφέρετε μόνο υλικό που μπορείτε νόμιμα να μοιραστείτε (χωρίς αντιγραμμένο κείμενο υπό πνευματικά δικαιώματα).
- Να είστε ευγενικοί: βλ. Κώδικα Δεοντολογίας.

## Προσθήκη λαογραφικού υλικού στο αρχείο

1. Ανοίξτε τη σελίδα (`index.html`, ή https://graiul.chiuta.ro) και πηγαίνετε στην καρτέλα «Add»: επιλέξτε τον τύπο, γράψτε το κείμενο ακριβώς όπως λέγεται (με τα διακριτικά του), δώστε τον κωδικό γλώσσας (`ro`, `hu`, `rom` …) και, αν τα γνωρίζετε, την περιοχή και την κομητεία· ένα αίνιγμα χρειάζεται το `answer` του, ένα ξόρκι το `purpose` του. Λεπτομέρειες: `docs/contributor-guide.md`.
2. Δώστε πάντα την πηγή: ένα βιβλίο ή μια ιστοσελίδα (με τη διεύθυνσή της), ή το πρόσωπο από το οποίο ακούσατε το κείμενο. Σημειώστε μια καταχώριση `sourced` μόνο όταν την αντιγράψατε από δημοσιευμένη πηγή με διεύθυνση ιστού, και `reviewed` μόνο όταν ένα πρόσωπο εκτός από εσάς την επιβεβαίωσε και έδωσε το όνομά του.
3. Ρωτήστε πριν δημοσιεύσετε ό,τι σας είπε κάποιος: πείτε ότι θα δημοσιευτεί με την πηγή του και υπό ποια άδεια, και ότι μπορεί να αρνηθεί ή να ζητήσει να μείνει ανώνυμος· έπειτα σημειώστε `collector` και `consent` (`informed`, ή `anonymised` όταν το όνομα αποκρύπτεται). Ένα ξόρκι χρειάζεται πάντα συναίνεση και δεν παρουσιάζεται ποτέ ως θεραπεία ή συμβουλή (βλ. `docs/collecting-guide.md`).
4. Αντιγράψτε μόνο ό,τι επιτρέπεται: έργα του δημόσιου τομέα με την παραπομπή τους, τη δική σας συλλογή, ή καταχωρίσεις για τις οποίες έχετε άδεια· ποτέ μια σύγχρονη συλλογή ολόκληρη.
5. Πατήστε «Check» (εμφανίζονται οι πανομοιότυπες και πολύ παρόμοιες καταχωρίσεις), έπειτα «Add to my list»· επαναλάβετε για κάθε καταχώριση, ή επικολλήστε μια λίστα στο «Add many at once».
6. Στην καρτέλα «Export» πατήστε «Download my entries as a contribution file (JSON)» και στείλτε το αρχείο σε ένα issue ή pull request· ένας συντηρητής εκτελεί `python scripts/import_bundle.py graiul-contribution-<date>.json` και μετά `python scripts/validate.py`.
7. Αν προτιμάτε αρχεία, αντιγράψτε το `data/items/example.json` στο `data/items/<lang>-<first words>.json` (οι πρώτες λέξεις χωρίς διακριτικά: `ro-cine-se-aseamana-se-aduna.json`· ένα δεύτερο στοιχείο με τις ίδιες πρώτες λέξεις παίρνει `-2`), επεξεργαστείτε το και εκτελέστε `python scripts/validate.py`.
