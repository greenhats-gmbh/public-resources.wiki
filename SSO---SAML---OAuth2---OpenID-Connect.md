# Allgemeines
Auf unseren Plattformen bieten wir unseren Kunden die Möglichkeit, sich über einen vertrauenswürdigen externen Anbieter anzumelden. So können wir eine hohe Account-Sicherheit bei gleichzeitigem Komfort für unsere Dienste gewährleisten. Derzeit unterstützen wir die folgenden Anbieter:

* Microsoft Entra (früher bekannt als Microsoft Azure AD)
* Google
* GitHub

Alle Anbieter werden über das OAuth 2.0 Protokoll authentifiziert. Wir haben den Scope auf ein absolutes Minimum reduziert, so dass keine unnötigen Berechtigungen / Daten gesammelt werden. Mehr dazu unter: https://www.greenhats.com/de/privacy/ (9. Single-Sign-On)

![image](https://github.com/greenhats-gmbh/public-resources/assets/26464774/b8dde205-010c-468c-8ff8-731639514252)

# training.greenhats.com
Auf dieser Plattform gilt ein striktes Whitelisting-Prinzip auf Domain-Ebene. Wenn die Domain (max.muster@`domain.com`) auf unserer Plattform registriert ist und entsprechende Lizenzen zugeordnet wurden, kann sich jeder Nutzer unter dieser Domain anmelden. Bei der Erstanmeldung wird der entsprechende Account automatisch erstellt, sofern die oben genannten Voraussetzungen erfüllt sind.

# tech.greenhats.com
Auf dieser Plattform werden nur Accounts zugelassen, die zuvor von unserem Team angelegt und mit entsprechenden Berechtigungen versehen wurden. Es ist wichtig, dass die E-Mail-Adresse, welche beim SSO-Provider hinterlegt ist, identisch mit der auf der Plattform hinterlegten ist. Eine Anmeldung ist nur mit einem bereits bestehenden Account über E-Mail oder SSO möglich. Bei Änderungswünschen ist das Operations Team unter operations@greenhats.com zu Geschäftszeiten erreichbar.

# Freigabe einer OAuth 2.0 Anwendung auf Unternehmensebene am Beispiel Microsoft Entra
Es ist gängige Praxis, dass neue Anwendungen von externen Dritten, die auf Daten von Microsoft Entra zugreifen möchten, im gesamten Unternehmen zunächst von einem Administrator genehmigt werden müssen.

Anwender erhalten unter diesen Bedingungen folgende Meldung

![image](https://github.com/greenhats-gmbh/public-resources/assets/26464774/88a1791d-c669-4c28-a4d3-d1d1f1fc67a2)


Die Freigabe für Microsoft Entra erfolgt einfach durch eine Anmeldung an einer unserer Plattformen durch einen Administrator des Tenants. Sobald dieser sich mit seinem Account authentifiziert hat, erhält er eine Meldung, die genutzt werden kann, um die Anwendung unternehmensweit zu aktivieren. Es ist wichtig zu beachten, dass der Herausgeber / Publisher der Anwendung `greenhats Login Service` die **greenhats GmbH** ist, die mit einem blauen Siegel als verifiziert gekennzeichnet ist.

![image](https://github.com/greenhats-gmbh/public-resources/assets/26464774/d0e757c1-92cf-4287-bf64-53e4847563bb)

