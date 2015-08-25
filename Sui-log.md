WS URI http://192.168.10.157:3200/SAORegistratorServer

~~~xml
<!-- Request -->
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ns2:startSession xmlns:ns2="urn:SOAPRegistratorServer"/>
  </soap:Body>
</soap:Envelope>

<!-- Response -->
<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:ns1="urn:SOAPRegistratorServer">
  <SOAP-ENV:Body>
    <ns1:startSessionResponse>
      <a-result>0</a-result>
    </ns1:startSessionResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
~~~
