The sending of AS2 messages is always the same, independent what component and technology you use for receiving.

The main class for creating a new AS2 request is `AS2ClientRequest`. It mainly encapsulates the content to be send.
The connection details need to be provided in an instance of class `AS2ClientSettings`.
The idea is that the connection details may be used for multiple transactions an can be reused.

The AS2 sending response is delivered in an object of class `AS2ClientResponse`. These information are not stored or the like by default.

See class [`MainSendToMendelsonTestServer`](https://github.com/phax/phase2/blob/master/phase2-lib/src/test/java/com/helger/phase2/supplementary/main/MainSendToMendelsonTestServer.java) as working example code on how to send to the Mendelson test server.
The code is excessively verbose to highlight the different options that you can use.

Please note: the Mendelson Test server does not support all signing and cryptographic algorithms supported by phase2.

### Errors

`AS2ClientResponse.hasException ()` returns `true` if sending failed. This includes a received synchronous MDN with an error disposition (e.g. `processed/Error: authentication-failed`) - in that case `getException ()` contains an `AS2DispositionException` and `getMDN ()` is still filled. MDNs with the `warning` modifier are not treated as an error.

### Custom HTTP headers and Basic Auth

All headers in `AS2ClientSettings.customHeaders ()` are sent as HTTP headers of the AS2 request. This can e.g. be used for HTTP Basic Auth:

```java
final String sCredentials = Base64.getEncoder ()
                                  .encodeToString ((sUserName + ":" + sPassword).getBytes (StandardCharsets.UTF_8));
aSettings.customHeaders ().setHeader (CHttpHeader.AUTHORIZATION, "Basic " + sCredentials);
```

### Asynchronous MDNs

An asynchronous MDN is requested by setting the URL it should be sent to with `AS2ClientSettings.setAsyncMDNUrl (String)`.
`AS2Client.sendSynchronous` returns before the MDN arrives, so the response contains no MDN in that case.

To verify the MIC of the asynchronous MDN when it arrives, the sender stores the original MIC in a "pending MDN info" file. Since v6.3.0 the folders can be set in the client settings:
* `setPendingMDNInfoFolder (String)` - the folder for the pending MDN info files. It must be the same folder that is used by the component receiving the asynchronous MDN (e.g. the `pendingmdninfo` attribute of the message processor in the [[Configuration file]]).
* `setPendingMDNFolder (String)` - the folder that is referenced in the pending MDN info files for a copy of the sent message. `AS2Client` does not create such a copy itself - see [[Architecture]] for details.
