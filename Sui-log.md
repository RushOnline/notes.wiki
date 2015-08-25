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



<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ns2:getState xmlns:ns2="urn:SOAPRegistratorServer"/>
  </soap:Body>
</soap:Envelope>

<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:ns1="urn:SOAPRegistratorServer">
  <SOAP-ENV:Body><ns1:getStateResponse>
    <a-state>0</a-state>
  </ns1:getStateResponse>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>



<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<ns2:showVideo xmlns:ns2="urn:SOAPRegistratorServer"/>
</soap:Body>
</soap:Envelope>

<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:ns1="urn:SOAPRegistratorServer">
<SOAP-ENV:Body>
<ns1:showVideoResponse>
<a-result>0</a-result>
</ns1:showVideoResponse>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>



<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
<soap:Body>
<ns2:getFacialImage xmlns:ns2="urn:SOAPRegistratorServer">
  <a-template-type>1</a-template-type>
</ns2:getFacialImage>
</soap:Body>
</soap:Envelope>

<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:ns1="urn:SOAPRegistratorServer">
<SOAP-ENV:Body>
<ns1:GetFacialImageResponse>
  <iReturnCode>6</iReturnCode>
  <iLeftEyeX>0</iLeftEyeX>
  <iLeftEyeY>0</iLeftEyeY>
  <iRightEyeX>0</iRightEyeX>
  <iRightEyeY>0</iRightEyeY>
  <bPresenceOfGlare>false</bPresenceOfGlare>
  <bViolationOfTheWhiteBalance>false</bViolationOfTheWhiteBalance>
  <bViolationOfCameraFocus>false</bViolationOfCameraFocus>
  <bContrastInTheEyeArea>false</bContrastInTheEyeArea>
  <bViolationOfFacePosition>false</bViolationOfFacePosition>
  <bUniformityOfFaceIllumination>false</bUniformityOfFaceIllumination>
  <bMultiFace>false</bMultiFace>
  <bNoFace>false</bNoFace>
</ns1:GetFacialImageResponse>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>

~~~
