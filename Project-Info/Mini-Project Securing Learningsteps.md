In dieser Phase des **LearningSteps**-Projekts besteht Ihr Ziel darin, Ihre Anwendung von einer Standard-HTTP-Bereitstellung auf eine sichere, produktionsreife HTTPS-Umgebung umzustellen. Dazu gehört die Absicherung der Daten während der Übertragung sowie die Gewährleistung, dass die sensiblen Komponenten Ihrer Sicherheitskonfiguration nicht in der Anwendung selbst gespeichert werden.

<aside>
📌

Sie können diese Herausforderung gerne auf eigene Faust angehen. Wenn Sie eine angeleitete Vorgehensweise bevorzugen, können Sie zunächst die folgenden Übungen absolvieren:

1.  https://learn.microsoft.com/en-us/azure/key-vault/general/quick-create-portal
2.  https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_16_UsingAzureKeyVaultForManagedIdentities.html
</aside>

## Ziele

- **Transportsicherheit:** Stellen Sie sicher, dass auf die Anwendung ausschließlich über eine sichere HTTPS-Verbindung zugegriffen werden kann.
- **Von Key Vault verwaltete Geheimnisse:** Zentralisieren Sie die Verwaltung von Geheimnissen und Zertifikaten, die für die sichere Kommunikation erforderlich sind, in einem dedizierten Tresor.

## **Von Key Vault verwaltete Geheimnisse**

Um eine geheimnisfreie Konfiguration zu erreichen, müssen Sie entscheiden, was in Ihren Key Vault verschoben werden soll.

### Erforderlich

- **SSL/TLS-Zertifikat:** Für diese Phase müssen Sie ein **selbstsigniertes Zertifikat** verwenden. Dieses Zertifikat und der zugehörige private Schlüssel sollten vom Vault verwaltet werden, um HTTPS zu ermöglichen.

### Optional

Wenn Sie die Anwendung weiter absichern möchten, versuchen Sie, auch Folgendes zu verwalten:

- **Datenbankverbindungszeichenfolgen**
- **API-Schlüssel:** Alle von der Anwendung verwendeten Geheimnisse von Drittanbietern.

## 2. Anforderungen

### A. Endpunktsicherheit (HTTPS)

Ihre Anwendung muss über eine sichere Verbindung mit SSL/TLS erreichbar sein.

- **Selbstsigniertes Zertifikat:** Generieren und verwenden Sie ein selbstsigniertes Zertifikat. Dies vermeidet die Komplexität einer öffentlichen Zertifizierungsstelle und demonstriert gleichzeitig den HTTPS-Handshake.
- **Erfolgskriterium:** Der Aufruf der `https://`-Version Ihrer Website zeigt eine sichere Verbindung an. *Hinweis: Bei der Verwendung selbstsignierter Zertifikate ist eine „Datenschutzwarnung“ zu erwarten und akzeptabel.*

### B. Verwaltung externer Geheimnisse und Zertifikate

Sensible Daten müssen von Ihrem Anwendungscode und den lokalen Konfigurationsdateien entkoppelt werden.

- **Anforderung:** Richten Sie einen Tresor ein, um Ihre Sicherheitsressourcen zu speichern. Ihre Anwendung sollte diese Ressourcen zur Laufzeit aus dem Tresor abrufen.
- **Erfolgskriterium:** In Ihrem Quellcode sind keine sensiblen Zertifikate oder privaten Schlüssel vorhanden; diese werden extern im Tresor verwaltet.

### C. Identitätsbasierter Zugriff

Der Zugriff auf den Tresor muss über die eigene Dienstidentität der Anwendung erfolgen.

- **Anforderung:** Implementieren Sie einen Mechanismus (z. B. **Managed Identity**), bei dem der Webanwendung auf Basis ihrer eigenen Identität spezifische Berechtigungen für den Zugriff auf den Tresor gewährt werden.
- **Erfolgskriterium:** Die Anwendung ruft Assets erfolgreich aus dem Tresor ab, ohne ein fest codiertes Geheimnis oder einen API-Schlüssel zur Authentifizierung zu verwenden.

## 3. Überprüfung und Einreichung

Legen Sie Nachweise für Folgendes vor:

1. **HTTPS-Zugriff:** Ein Screenshot Ihres Browsers, der über eine `https://`-URL auf die Anwendung zugreift.
2. **Vault-Konfiguration:** Nachweis, dass Ihre Sicherheitsressourcen (Zertifikate oder Schlüssel) in Ihrem verwalteten Vault gespeichert sind.
3. **Identität & Zugriff:** Nachweis, dass der Anwendungsidentität die Berechtigungen „Secret User“ oder „Certificate User“ für den Vault erteilt wurden.

