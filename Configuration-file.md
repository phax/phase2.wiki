## AS2 Configuration file

A special XML configuration file must be used to configure the AS2 handling. It contains:
* a reference to the keystore to be used (in element `certificates`)
* a reference to a partnership factory (storing the exchange combinations) (in element `partnerships`)
* a list of modules that are executed when a message is received (in elements `module`)
  
**Note:** Alternatively you can also use a code based configuration. See e.g. https://github.com/phax/phase2/blob/master/phase2-servlet/src/test/java/com/helger/phase2/servlet/example/AS2ReceiveXServletHandlerCodeConfig.java for an example.

See page [[Architecture]] for the description of the different modules.

See page [[Partnership attributes]] for the sender/receiver IDs and attributes that can be configured per partnership.

General rules:
* The name of the root element is not checked.
* In the servlet configuration (`phase2-servlet`), only the child elements `certificates`, `partnerships` and `processor` are allowed. Any other element stops loading with the error "Undefined tag". The standalone server supports additional elements - see [Server specific configuration](#server-specific-configuration).
* Every element creating a component must have a `classname` attribute.
* All other XML attribute names of a component are case insensitive, because they are converted to lower case when read (so `pendingMDN` and `pendingmdn` are the same).
* The macro `%home%` is replaced with the parent directory of the configuration file. This replacement happens only when a value starts with `%home%`.

Complete example configuration file for the servlet:
 
```xml
<?xml version="1.0" encoding="utf-8"?>
<phase2>
  <!-- [required] The keystore to be used
       Note: changes to the certificates are written back to the file, unless autosave="false" is set
  -->
  <certificates classname="com.helger.phase2.cert.CertificateFactory"
                type="pkcs12" 
                filename="%home%/server-certs.p12"
                password="mypassword" />
                
  <!-- [required] The pro-forma partnership factory -->                  
  <partnerships classname="com.helger.phase2.servlet.util.AS2ServletPartnershipFactory"
                filename="%home%/server-partnerships.xml"
                disablebackup="true" />
 
  <!-- [required] the processing queue -->
  <processor classname="com.helger.phase2.processor.DefaultMessageProcessor"
             pendingMDN="%home%/pendingMDN"
             pendingMDNinfo="%home%/pendinginfoMDN">

    <!-- [optional] Store sent MDNs to a file -->
    <module classname="com.helger.phase2.processor.storage.MDNFileModule"
            filename="%home%/mdn/$date.uuuu$/$date.MM$/$mdn.msg.sender.as2_id$-$mdn.msg.receiver.as2_id$-$mdn.msg.headers.message-id$"      
            protocol="as2"
            tempdir="%home%/temp"
            charset="utf-8" />

    <!-- [optional] Store received messages and headers to a file -->
    <module classname="com.helger.phase2.processor.storage.MessageFileModule"
            filename="%home%/inbox/$date.uuuu$/$date.MM$/$msg.sender.as2_id$-$msg.receiver.as2_id$-$msg.headers.message-id$"
            header="%home%/inbox/msgheaders/$date.uuuu$/$date.MM$/$msg.sender.as2_id$-$msg.receiver.as2_id$-$msg.headers.message-id$"    
            protocol="as2"
            tempdir="%home%/temp"
            charset="utf-8" />

    <!-- [required] The main receiver module that performs the message parsing.
         This module also sends synchronous MDNs back.
         Note: no port is needed, because the servlet container receives the messages
    -->
    <module classname="com.helger.phase2.servlet.util.AS2ServletReceiverModule"      
            errordir="%home%/inbox/error/$date.uuuu$/$date.MM$"
            errorformat="$msg.sender.as2_id$, $msg.receiver.as2_id$, $msg.headers.message-id$"
            errorstorebody="false"/>

    <!-- To process the documents further than just storing them to disk, implement
         class AbstractProcessorModule and register the module here.
         See the phax/as2-peppol-servlet project on how to handle e.g. SBDH documents 
    -->                      
  </processor>
</phase2>
```

### Component attributes

The attributes of the components used in the example above:

| Component | Attribute | Required | Description |
|-----------|-----------|----------|-------------|
| `CertificateFactory` | `filename` | yes | The keystore file. |
| | `type` | no | The keystore type, default `pkcs12`. |
| | `password` | no | The keystore password. |
| | `autosave` | no | Write changes to the certificates back to the keystore file. Default `true`. |
| `AS2ServletPartnershipFactory` | `filename` | yes | The partnership XML file. Changes are written back to this file. |
| | `disablebackup` | no | If present (with any value), no backup is created before the partnership file is overwritten. |
| `DefaultMessageProcessor` | `pendingmdn` | for async MDNs | The directory to store messages waiting for an asynchronous MDN. |
| | `pendingmdninfo` | for async MDNs | The directory to store the information about messages waiting for an asynchronous MDN. |
| `MDNFileModule`, `MessageFileModule` | `filename` | yes | The file name to store the MDN or message to. Supports [parameters](#parameters). |
| | `protocol` | no | Only handle messages of this protocol (`as2`). |
| | `tempdir` | no | If set, the data is first written to a temporary file in this directory and then moved to the target. |
| | `charset` | no | The character set used when writing. Default: the system default. |
| `MessageFileModule` | `header` | no | The file name to store the message headers to. Supports [parameters](#parameters). |
| `AS2ServletReceiverModule` | `errordir` | no | The directory to store messages that failed to be processed. Supports [parameters](#parameters). |
| | `errorformat` | no | The file name of failed messages in `errordir`. Supports [parameters](#parameters). Default `$date.uuuuMMddhhmmss$`. |
| | `errorstorebody` | no | Also store the message body of failed messages. Default `false`. |
| | `quoteheadervalues` | no | Quote the HTTP header values of the HTTP response (e.g. a synchronous MDN). Default `false`. Deprecated since v6.3.3 and will be removed, as quoting the whole header value creates invalid HTTP headers. |

The non-servlet `AS2ReceiverModule` additionally supports `port` (the port to listen on) and `address` (the address to bind to).

### Parameters

All the elements between `$...$` are replaced with actual message content. Use `$$` to get a literal `$`.
Each element is split by dots, and is explained below:
* `date` - date related parameters
    * `xxx` - contains the Java date time pattern - see https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/format/DateTimeFormatter.html for a detailed explanation. Note: use `uuuu` for the year.
* `msg` - message related parameters
    * `sender` - contains sender parameters
        * Example: `msg.sender.as2_id` - access the parameter `as2_id` of the message sender
    * `receiver` - contains receiver parameters
        * Example: `msg.receiver.as2_id` - access the parameter `as2_id` of the message receiver
    * `attributes` - contains internal attributes. Key names are case sensitive.
        * Example: `msg.attributes.as2_url` - access the attribute `as2_url` containing the target URL of a message
    * `headers` - contains HTTP headers. If a header occurs more than once, each value is printed delimited by `, `. Header names are case-insensitive.
        * Example: `msg.headers.host` - access the HTTP header `host`
    * `content-disposition.filename` - special case that contains the `filename` attribute from the `Content-Disposition` header.
* `mdn` - message MDN related parameters
    * `sender` - contains sender parameters
        * Example: `mdn.sender.as2_id` - access the parameter `as2_id` of the MDN sender
    * `receiver` - contains receiver parameters
        * Example: `mdn.receiver.as2_id` - access the parameter `as2_id` of the MDN receiver
    * `attributes` - contains internal attributes. Key names are case sensitive.
        * Example: `mdn.attributes.DISPOSITION` - access the attribute `DISPOSITION` containing the disposition of an async MDN.
    * `headers` - contains HTTP headers. If a header occurs more than once, each value is printed delimited by `, `. Header names are case-insensitive.
        * Example: `mdn.headers.host` - access the HTTP header `host`
    * `text` - contains the MDN payload as a string
        * Example: `mdn.text.anything` - access the MDN payload. Note the `anything` value can really be anything but MUST be provided.
    * `msg` - contains the message related parameter (see above)
        * Example: `mdn.msg.sender.as2_id` - access the parameter `as2_id` of the message sender
* `rand` - random values
    * `xxx` - create a random number with `n` digits (where `n` is the number of `x` in the value). For a example to create a random number between 00 and 99 use `xx` whereas for a random number between 00000 and 99999 use `xxxxx`. Leading zeroes are always kept.

Not all parameters are available everywhere. Using a parameter that is not available results in an error.

| Where | Available parameters |
|-------|----------------------|
| `MessageFileModule` (`filename`, `header`) | `date`, `msg` |
| `MDNFileModule` (`filename`) | `date`, `mdn` |
| Receiver modules (`errordir`, `errorformat`) | `date`, `msg` |
| `AS2DirectoryPollingModule` (error file names) | `date`, `msg` |
| `DirectoryResenderModule` (error file names) | `date` |
| Partnership attribute `messageid` | `date`, `msg`, `rand` |

The partnership attributes `subject` and `mdnsubject` use the `msg` parameters without the `msg.` prefix (e.g. `$sender.as2_id$`) - see [[Partnership attributes]].

### Server specific configuration

The standalone server (`phase2-server`, class `AS2ServerXMLSession`) reads the same file format and supports the following in addition:

| Element / attribute | Description |
|---------------------|-------------|
| Root attribute `CryptoVerifyUseCertificateInBodyPart` | `true` or `false` - the session default for using a certificate contained in a signed message for verification. Default `true`. Can be overridden per partnership with `verify_use_cert_in_body_part`. |
| Root attribute `CryptoSignIncludeCertificateInBodyPart` | `true` or `false` - the session default for including the signing certificate in signed messages. Default `true`. Can be overridden per partnership with `sign_include_cert_in_body_part`. |
| Element `commands` | The command registry, e.g. `com.helger.phase2.server.cmd.XMLCommandRegistry` with the attribute `filename` pointing to the command definition file (see `commands.xml` in the server module). |
| Element `commandProcessors` | Contains `commandProcessor` child elements, each defining a way to enter commands: `com.helger.phase2.server.cmdprocessor.StreamCommandProcessor` (console) or `com.helger.phase2.server.cmdprocessor.SocketCommandProcessor` (network, with the attributes `portid`, `userid` and `password`). |

Note: the two root attributes are read with their exact (case sensitive) names. The example `config.xml` of the server module contains them with a leading underscore (`_CryptoVerifyUseCertificateInBodyPart`), which means they are not active there.

The server also offers the certificate factory `com.helger.phase2.server.app.cert.ServerCertificateFactory`. It supports the additional attribute `interval` - if set, the keystore file is checked for changes every `interval` seconds.

See [[phase2-server|Submodule phase2‐server]] for how to start the server.
