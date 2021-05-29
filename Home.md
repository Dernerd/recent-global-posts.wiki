Aktuelle globale Beiträge
Mit "Letzte globale Beiträge" kannst Du eine Liste der letzten Beiträge aus Deinem Multisite-Netzwerk auf Deiner Hauptwebseite anzeigen.
Gebaut für Dein Netzwerk
Dieses Plugin nutzt die Leistung von Multisite Beitragsindex, um aktuelle Beiträge überall auf Deiner Hauptwebswite mithilfe von Shortcodes dynamisch zu veröffentlichen - auf Seiten, Posts und Widget-Bereiche, z.B. eine Seitenleiste oder eine Fußzeile. Aktuelle globale Beiträge wurde von WordPress-Netzwerkexperten entwickelt und unterstützt und bietet den sicheren, zuverlässigen Service, den Du für den Betrieb einer erfolgreichen Multisite- oder BuddyPress-Community benötigst.

Hilf Benutzern, neue Inhalte aus Deinem Netzwerk zu entdecken, und stärke Dein Gemeinschaftsgefühl mit den neuesten globalen Beiträgen.

Verwendung
Anzeigen Deiner Netzwerkbeiträge
Du kannst Deine letzten Beiträge überall auf Deiner Webseite anzeigen, indem Du einfach einen Shortcode hinzufügst. Der Basis-Shortcode lautet:

[globalrecentposts]
Daraufhin wird eine einfache Liste der verknüpften Titel der 5 neuesten Beiträge in Deinem Netzwerk angezeigt.

Du kannst jedoch die folgenden Attribute verwenden, um wirklich anzupassen, welche Inhalte angezeigt werden sollen und wie sie angezeigt werden:

number="5" - Wie viele Beiträge Du anzeigen möchtest
title_characters="250" - Maximale Anzahl von Zeichen in jedem Titel.
content_characters="200" - Maximale Anzahl von Zeichen im Inhalt jedes Eintrags
title_content_divider="-" - Was ist zu verwenden, um den Titel vom Inhalt zu trennen. Wenn dieser Parameter nicht enthalten ist, wird der Inhalt unter dem Titel angezeigt.
title_link="no" - Standardmäßig verlinkt der Titel auf den Beitrag. Damit kannst du den Link entfernen.
show_avatars="yes" - Zeigt den Avatar des Autors an, wenn Avatare auf Deiner Webseite verwendet werden.
avatar_size="32" - Legt die quadratische Größe der Avatare fest.
posttype="post-type" - Verwende diese Option, um den anzuzeigenden Beitragstyp anzugeben. Standard ist "post". Beachte, dass Du nur einen Beitragstyp angeben kannst.
Wenn Du also zum Beispiel die 3 neuesten Beiträge mit einem kleinen Auszug und einem Autoren-Avatar anzeigen möchtest, kannst Du dies so verwenden:

[globalrecentposts number="3" content_characters="200" show_avatars="yes" avatar_size="32"]
Der obige Shortcode würde auf Deinerer Webseite so etwas erzeugen:

Recent Network Posts Avatar List

Gefällt Dir das Standard-Styling nicht? Du kannst diese Parameter auch verwenden, um Text- oder HTML-Elemente hinzuzufügen, um den Inhalt sowie das Layout und das Styling wirklich anzupassen:

title_before="text or HTML element" - Wird vor dem Titel jedes Eintrags ausgeführt.
title_after="text or HTML element" - Wird nach dem Titel jedes Eintrags ausgeführt.
global_before="text or HTML element" - Wird oberhalb der Liste der Einträge ausgeführt.
global_after="text or HTML element" - Wird unter der Liste der Einträge ausgeführt.
before="text or HTML element" - Wird vor jedem Eintrag ausgeführt.
after="text or HTML element" - Wird nach jedem Eintrag ausgeführt.
Hier ist ein Beispiel-Shortcode mit einigen dieser zusätzlichen Parameter. Du wirst feststellen, dass wir Schlagzeilen-Tags für die Titel und eine benutzerdefinierte Klasse für jeden Eintrag hinzugefügt haben, damit wir die Ausgabe mit etwas benutzerdefiniertem CSS gestalten können.

[globalrecentposts number="2" content_characters="200" global_before="Hier sind unsere neuesten Beiträge. Genießen!" before="" after="" show_avatars="yes" avatar_size="48" title_before="" title_after=""]

Der obige Shortcode könnte so etwas anzeigen (beachte, dass das tatsächlich zu verwendende CSS stark von Deinem Theme abhängt, daher haben wir das hier nicht aufgenommen).

Recent Network Posts Styled List
