# Grundlegendes Beispiel
Anhand dieses Beispiels soll die grundlegende Funktionsweise der Orchestration Engine beschrieben werden.

## Orchestrion Engine und Webservices starten
Zunächst müssen die Orchestration Engine und die für das Beispiel notwendigen Webservices (**Order** und **Market**) gestartet werden. Bei der Entwicklung des Systems wurde unteranderem darauf geachtet, dass die Orchestrion Engine und alle Webservices lokal (über localhost) erreichbar sind.

1. Die Orchestration Engine und der zugehörige Wevserver starten: `java -jar target/RESTFlow-0.0.1.jar`
2. In den Ordner des Market Webservices navigieren: `cd .../RESTFlow/examples/basic/webservices/MockWebservice-Market`
3. Webservice compilieren: `mvn package`
4. Market Webservice starten: `java -jar target/market-0.0.1-SNAPSHOT.jar`
5. In den Ordner des Order Webservices navigieren: `cd .../RESTFlow/examples/basic/webservices/MockWebservice-Order`
6. Webservice compilieren: `mvn package`
7. Order-Webservice starten: `java -jar target/order-0.0.1-SNAPSHOT.jar`

Um die Funktionalität der beiden gestarteten Webservices zu testen, können die im folgenden [Abschnitt](https://github.com/N-I-K-E-Lx64/RESTFlow/wiki/Basic-Beispiel#test-webservices) beschriebenen Operationen verwendet werden.

## Workflow Definition erstellen
Bevor die Orchestrion Engine mit der Ausführung eines Geschäftsprozesses beginnen kann, muss das zugehörige Workflow Modell zuerst in eine ausführbare Repräsentation des Geschäftsprozesses (**Workflow Definition**) umgewandelt werden. Dafür ist es essenziell, dass die benötigten Dateien innerhalb des Systems gespeichert sind.

8. Dateien hochladen:
  - POST Anfrage an `http://localhost:8080/uploadMultipleFiles`
  - Body:
    - **form-data**
    - `files`: Array mit den hochzuladenen Dateien; Alle benötigten Dateien (Workflow-Modell und die beiden RAML Dokumente) befinden sich innerhalb des `/RESTFlow/examples/basic/files` Ordners
    - `project`: Name des Ordners, wo die hochgeladenen Dateien gespeichert werden sollen (*basicExample*)
9. Workflow Definition erstellen:
  - POST Anfrage an `http://localhost:8080/workflow/administration/createWorkflowDefinition`
  - Body:
    - **form-data**
    - `project`: Name des Ordners, wo die Dateien zu finden sind (*basicExample*)
    - `workflowModel`: Dateiname des entsprechenden Workflow-Modells (*workflow.json*)
  - Response: Name der umgewandelten Definition (wird im nächsten Schritt benötigt)

## Ausführung starten
Sobald die entsprechende Workflow Definition erstellt wurde, können beliebig viele Instanzen des Workflows erstellt und deren Ausführung anschließend gestartet werden:

10. Neue Instanz erstellen und Ausführung starten:
  - POST Anfrage an `http://localhost:8080/workflow/start`
  - Body:
    - **form-data**
    - `name`: Name der Instanz (*basicExampleInstance1*)
    - `definition`: Name der jeweiligen Definition (*basicExample*)
11. User-Parameter übermitteln:
  - POST Anfrage an `http://localhost:8080/workflow/setUserParameter`
  - Body:
    - **budget**
      ```json
      {
      	"workflowInstance" : "basicExampleInstance1",
      	"parameter" : "budget",
      	"type" : "INTEGER",
      	"value" : "2000"
      }
      ```
    - **partNumber**
      ```json
      {
      	"workflowInstance" : "basicExampleInstance1",
      	"parameter" : "partNumber",
      	"type" : "String",
      	"value" : "TRFR2004"
      }
      ```

### Test Webservices

Das Beispiel wurde so konstruiert, dass alle Webservices und die Orchestration Engine lokal (über localhost) erreichbar sind.
Die Funktion der beiden, für das Beispiel notwendigen, Webservices kann mithilfe zweier Anfragen getestet werden:

**Market**:
- Post Anfrage an `http://localhost:8081/getBestOffer`
- Body:
    ```json
    {
      "partNumber": "TRFR2004",
      "budget": 2000
    }
    ```
**Order**:
- Post Anfrage an `http://localhost:8082/placeOrder`
- Body:
  ```json
  {
    "material": {
        "number": "TRFR2004",
        "description": "Touringrahmen-Silber",
        "price": 10,
        "currency": "EUR",
        "type": "ROH",
        "plant": "HD00",
        "purchaseorg": "DE00",
        "purchasegroup": "E00",
        "vendor": "0000122004"
    },
    "suppliernumber": "0000122004",
    "quantity": 200
  }
  ```