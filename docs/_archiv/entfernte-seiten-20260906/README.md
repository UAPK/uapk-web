# Entfernte Seiten — Stand des letzten veroeffentlichten Builds

`terms.html` und `support.html` sind der **wortgleiche letzte veroeffentlichte
Stand** von `uapk.info/terms/` und `uapk.info/support/`, gezogen am 2026-09-06
aus dem Zweig `gh-pages` von `UAPK/gateway` (Commit `3c002139`, 2026-05-11).

## Warum sie hier liegen

Beide Seiten sind heute **404**. Ihre Quellen sind aus `website/src/pages/`
entfernt worden; im Verzeichnis stehen nur noch `about`, `imprint`, `privacy`
und `security`. Der Zweig `gh-pages` war bis heute die einzige verbliebene
Kopie — und er liegt in einem Repository, das seit dem 2026-09-06 privat ist.
Ohne diese Sicherung waeren die Texte praktisch nicht mehr auffindbar.

## Warum sie nicht einfach wiederhergestellt wurden

`terms.html` sind **Allgemeine Geschaeftsbedingungen** eines kommerziellen
Dienstes: Wirksamkeitsdatum 15. April 2026, Gerichtsstand Koeln, Haftungs-
begrenzung, Betreiber „UAPK Project c/o Hucke & Sanker". `support.html` nennt
Reaktionszeiten und den Meldeweg `security@uapk.info`.

Diese Texte aus gerendertem HTML zurueckzubauen und unter dem Namen der Kanzlei
neu zu veroeffentlichen, ist eine Rechtsentscheidung, keine Aufraeumarbeit.

## Was daran offen ist

`api.uapk.info` **laeuft** (gemessen 2026-09-06: `/docs` liefert 200), und die
Startseite wirbt weiter mit „Pricing" und „Pilot Program". Die AGB, die genau
diesen Dienst regeln sollen, sind nicht erreichbar. Der Fuss der Seite verlinkt
sie nicht mehr, es gibt also keinen toten Link — aber auch keine geltenden
Bedingungen an einer Stelle, an der ein Nutzer sie suchen wuerde.

**Impressum und Datenschutzerklaerung sind erreichbar** (beide 200) — die
Impressumspflicht ist nicht betroffen.

Zu entscheiden ist: gelten diese Bedingungen noch, dann gehoeren sie zurueck auf
die Seite; oder das kommerzielle Angebot ist zurueckgezogen, dann gehoert
„Pricing" von der Startseite.

## Nachtrag 2026-12-12

`terms.html` und `support.html` sind aus dem Baum entfernt (David, Akte 2397): beide nannten eine
frühere Privatanschrift im Betreiberblock. Der Inhalt ist über die Git-Historie (Commit `f2a87f6`)
weiter erreichbar, bis die Historie bereinigt oder das Repository privat gestellt ist.
