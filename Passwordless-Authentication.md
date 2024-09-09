# Einführung

https://github.com/greenhats-gmbh/public-resources/assets/26464774/b82d7634-3f08-4c86-a944-bac44f01220a

# E-Mail Whitelisting für die greenhats<sup>&reg;</sup> Plattformen


## TL;DR

|Name|Wert|
|---|---|
|E-Mail Domain|auth.greenhats.com|
|Absender IP|198.244.61.235|
|Link Domains|tech.greenhats.com, training.greenhats.com|

## Hintergrund
Die greenhats Plattformen verwenden entweder Magic Link oder E-Mail Authentifizierung zur Authentifizierung während des Anmeldevorgangs. Es ist von entscheidender Bedeutung, dass Kunden in der Lage sind, diese E-Mails zu empfangen, um einen reibungslosen Ablauf ihrer greenhats Journey zu gewährleisten. Dieses Whitepaper erläutert den Ansatz von greenhats bezüglich des E-Mail-Whitelisting-Prozesses und beschreibt die Maßnahmen, die bereits ergriffen wurden, um sicherzustellen, dass E-Mails erfolgreich zugestellt werden.

Wir haben eine Reihe von Maßnahmen ergriffen, um sicherzustellen, dass E-Mails nicht als bösartig oder Spam eingestuft werden. Obwohl es keine Garantie für eine hundertprozentige Zustellung gibt, wurden die folgenden Schutzmechanismen eingerichtet:

**SPF (Sender Policy Framework)** Das SPF-Protokoll ermöglicht die Authentifizierung der Absender-IP-Adresse.

**DKIM (DomainKeys Identified Mail)** DKIM stellt die Integrität und Authentizität von E-Mail-Inhalten sicher. Wir signieren ausgehende E-Mails von der Domain auth.greenhats.com mit einem digitalen Schlüssel, der von den Empfängern verifiziert werden kann.

**DMARC (Domain-based Message Authentication, Reporting, and Conformance)** DMARC kombiniert SPF und DKIM, um die Authentizität von E-Mails zu überprüfen, und ermöglicht es Absendern, Richtlinien für die Zustellung von E-Mails festzulegen. Wir haben eine DMARC-Richtlinie für die Domain auth.greenhats.com implementiert, um die Zustellbarkeit zu verbessern.

**Dedizierte IP-Adresse** Wir verwenden eine dedizierte IP-Adresse für den E-Mail-Versand. Dadurch wird das Risiko minimiert, dass die IP-Adresse auf Blacklists landet oder mit anderen verdächtigen Aktivitäten in Verbindung gebracht wird.

## Whitelisting

Um sicherzustellen, dass Kunden erfolgreich E-Mails von greenhats erhalten, wird empfohlen, die folgenden allgemeinen Schritte für das Whitelisting durchzuführen.

### E-Mail Whitelisting
Fügen Sie die Absender-E-Mail-Adresse noreply@auth.greenhats.com zu Ihrer Liste vertrauenswürdiger Kontakte oder Ihrem Adressbuch hinzu. Dadurch wird der E-Mail-Client angewiesen, E-Mails von dieser Adresse nicht als Spam zu markieren und in den Posteingang zuzustellen.

### Domain Whitelisting
Whitelisten Sie die Domain auth.greenhats.com, um sicherzustellen, dass E-Mails von dieser Domain nicht als bösartig eingestuft oder blockiert werden.

### Link Whitelisting
Stellen Sie sicher, dass Link-Filter, Link-Inspection oder ähnlich funktionierende Systeme in Ihrem Netzwerk oder E-Mail-Clients die Links zu den Domains training.greenhats.com und tech.greenhats.com als vertrauenswürdig einstufen. Ein automatischer Scan / Besuch der Login-Links durch eine Software hat keinen Einfluss auf die Gültigkeit. Erst nach Bestätigung durch einen erneuten Klick erfolgt der eigentliche Login.

### IP Whitelisting
Kunden können auch IP Whitelisting in Betracht ziehen, um eine noch sicherere Methode des E-Mail-Empfangs zu nutzen. Dabei wird die Absender-IP-Adresse 198.244.61.235 als vertrauenswürdige IP-Adresse in die entsprechende Firewall oder den E-Mail-Server eingetragen. Damit wird sichergestellt, dass E-Mails von dieser IP-Adresse immer zugestellt werden und nicht durch andere Sicherheitsmaßnahmen blockiert werden.

## Hinweis zu Änderungen
E-Mail Whitelisting ist für die reibungslose Nutzung unserer Dienste unerlässlich. Wir haben bereits verschiedene Maßnahmen ergriffen, um die Zustellbarkeit zu verbessern, können diese jedoch nicht dauerhaft garantieren. Bei Änderungen der relevanten Daten informieren wir alle Kunden rechtzeitig, um eine Unterbrechung des E-Mail-Empfangs zu vermeiden.

Starten Sie jetzt Ihre Security Journey mit greenhats<sup>&reg;</sup>