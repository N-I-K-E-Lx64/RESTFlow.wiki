# Grundlegendes Beispiel
Anhand dieses Beispiels soll die grundlegende Funktionsweise der Orchestration Engine beschrieben werden:

## Start Orchestrion Engine
Zunächst müssen die Orchestration Engine und die für das Beispiel notwendigen Webservices (**Order** und **Market**) gestartet werden:
1. Die Orchestration Engine und der zugehörige Wevserver starten: `java -jar target/RESTFlow-0.0.1.jar`
2. In den Ordner des Market Webservices navigieren: `cd .../RESTFlow/examples/basic/webservices/MockWebservice-Market`
3. Webservice compilieren: `mvn package`
4. Market Webservice starten: `java -jar target/market-0.0.1-SNAPSHOT.jar`
5. In den Ordner des Order Webservices navigieren: `cd .../RESTFlow/examples/basic/webservices/MockWebservice-Order`
6. Webservice compilieren: `mvn package`
7. Order-Webservice starten: `java -jar target/order-0.0.1-SNAPSHOT.jar`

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
