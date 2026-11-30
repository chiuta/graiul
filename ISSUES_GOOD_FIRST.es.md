# Buenas primeras tareas

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · **Español** · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Añadir refranes de tu región con `region` y `county` rellenos y una fuente para cada uno (de una obra publicada, o de una persona que aceptó: entonces también `collector` y `consent`)
- [ ] Añadir adivinanzas (ghicitori) con su `answer`, de una fuente publicada o de dominio público
- [ ] Añadir conjuros (descântece) con `purpose`, `collector` y `consent`, solo con el consentimiento informado del portador y nunca como consejo médico
- [ ] Añadir villancicos (colinde) tradicionales o de dominio público, con su fuente
- [ ] Añadir entradas de los húngaros de Rumanía (`lang: hu`, región Transilvania) de una fuente citada
- [ ] Añadir traducciones al francés (`translations.fr`) a los refranes que ya están en el archivo, si escribes francés
- [ ] Hacer que un folclorista o hablantes nativos revisen los 10 refranes iniciales y fijar `status: reviewed` con `reviewed_by`
- [ ] Hacer que hablantes nativos revisen los textos de la interfaz en `src/i18n.mjs` (francés, italiano, español, portugués, alemán, húngaro); se escribieron con un asistente de IA
- [ ] Sustituir el diagrama de casillas del mapa por un mapa real dibujado a partir de un GeoJSON local de los condados de dominio público, manteniendo una alternativa de texto y el filtro por condado
- [ ] Hacer que la detección de duplicados vea dos refranes que dicen lo mismo con otras palabras (por ejemplo a través de sus traducciones), con pruebas

Créalas todas en GitHub con `scripts/create_issues.sh` (requiere la CLI `gh`).
