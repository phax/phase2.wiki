## Partnership attributes

A partnership (class `com.helger.phase2.partner.Partnership`) describes one sender/receiver combination. It consists of
* a name,
* the **sender IDs** and the **receiver IDs** - identifying the two parties,
* a set of free **attributes** - controlling how messages between the two parties are sent and received.

All names are defined as constants in class `com.helger.phase2.partner.CPartnershipIDs` (`PID_*` for the IDs, `PA_*` for the attributes).
For each of them, class `Partnership` offers typed getters and setters, so that code based configurations do not need to deal with the plain strings.

The partnerships are provided by an `IPartnershipFactory`. This page uses the XML format of the `XMLPartnershipFactory` (and its subclasses like `AS2ServletPartnershipFactory`) in the examples.
For the MongoDB based storage see [MongoDB partnership factory](#mongodb-partnership-factory) below.

### Example

```xml
<partnerships>
  <partner name="OpenAS2A" as2_id="OpenAS2A" x509_alias="OpenAS2A_alias" email="as2@example.org"/>
  <partner name="OpenAS2B" as2_id="OpenAS2B" x509_alias="OpenAS2B_alias" email="as2@example.com"/>

  <partnership name="OpenAS2A-OpenAS2B">
    <sender name="OpenAS2A"/>
    <receiver name="OpenAS2B"/>
    <attribute name="subject" value="From $sender.as2_id$ to $receiver.as2_id$"/>
    <attribute name="as2_url" value="http://localhost:10080"/>
    <attribute name="as2_mdn_to" value="as2@example.org"/>
    <attribute name="as2_mdn_options" value="signed-receipt-protocol=optional, pkcs7-signature; signed-receipt-micalg=optional, sha-256"/>
    <attribute name="encrypt" value="aes256-cbc"/>
    <attribute name="sign" value="sha-256"/>
  </partnership>
</partnerships>
```

Notes on the XML format:
* A `partner` element defines reusable sender/receiver IDs. The `name` attribute is required.
* The `sender` and `receiver` elements of a `partnership` may reference a `partner` by `name`. All other XML attributes on `sender` and `receiver` are added as IDs and overwrite the ones of the referenced partner.
* The XML attribute names of `partner`, `sender` and `receiver` are converted to lower case.
* Each partnership attribute is an `attribute` element with `name` and `value`.

### Sender and receiver IDs

| ID | Java accessor | Description |
|----|---------------|-------------|
| `as2_id` | `get/setSenderAS2ID`, `get/setReceiverAS2ID` | The AS2 ID of the party. Used in the `AS2-From` and `AS2-To` HTTP headers and to find the partnership of a received message. |
| `x509_alias` | `get/setSenderX509Alias`, `get/setReceiverX509Alias` | The alias of the party's certificate (and private key, for the local party) in the certificate factory. Used for signing, encrypting, decrypting and verifying. |
| `email` | `get/setSenderEmail`, `get/setReceiverEmail` | The email address of the party. Used in the `From` HTTP header of sent messages (sender) and of created MDNs (receiver). |

Additional IDs can be set with `setSenderID`/`setReceiverID` and are also used to find a matching partnership.

### Attributes

The column "Side" names where an attribute takes effect:
* **Send** - when sending a message (and handling the MDN returned for it)
* **Receive** - when receiving a message (and creating the MDN for it)

Boolean attributes marked with "`true` only" take effect only with the exact value `true`.
Attributes with a "session default" fall back to the respective setting of the AS2 session if they are not set.

#### Transport and MDN

| Attribute | Side | Values and default | Java accessor | Description |
|-----------|------|--------------------|---------------|-------------|
| `as2_url` | Send | URL | `get/setAS2URL` | The URL the message is sent to. Also used for the `Recipient-Address` header. |
| `as2_mdn_to` | Send | Any value | `get/setAS2MDNTo` | If set, an MDN is requested. The value is used as the `Disposition-Notification-To` header. |
| `as2_mdn_options` | Send | e.g. `signed-receipt-protocol=optional, pkcs7-signature; signed-receipt-micalg=optional, sha-256` | `get/setAS2MDNOptions` | The value of the `Disposition-Notification-Options` header, defining whether and how the MDN should be signed. |
| `as2_receipt_option` | Send | URL | `get/setAS2ReceiptDeliveryOption` | The URL the asynchronous MDN should be sent to (`Receipt-Delivery-Option` header). If set (together with `as2_mdn_to`), an asynchronous MDN is requested, otherwise a synchronous one. |
| `retries` | Send | Integer, default `0` | `get/setAttribute` | The number of retries when sending fails. If also given in the sender module or in the send options, the minimum of the values is used. |
| `blockerrormdn` | Receive | Presence only | `is/setBlockErrorMDN` | If present (with any value), no MDN is sent when processing a received message fails. For partners that do not report received error MDNs. |
| `mdnsubject` | Receive | Text with [placeholders](#placeholders), default `Your Requested MDN Response` | `get/setMDNSubject` | The `Subject` header of created MDNs. |

#### Message details

| Attribute | Side | Values and default | Java accessor | Description |
|-----------|------|--------------------|---------------|-------------|
| `subject` | Send | Text with [placeholders](#placeholders) | `get/setSubject` | The `Subject` header of sent messages. Applied when the partnership factory fills in the partnership of a message. |
| `messageid` | Send | Text with [placeholders](#placeholders), default `phase2-$date.ddMMuuuuHHmmssZ$-$rand.1234$@$msg.sender.as2_id$_$msg.receiver.as2_id$` | `get/setMessageIDFormat` | The format of the `Message-ID` of sent messages. The enclosing `<` and `>` are added automatically. |
| `mid_date_format` | Receive | Date pattern, default `ddMMuuuuHHmmssZ` | `get/setDateFormat` | The date pattern used in the `Message-ID` of created MDNs. |
| `content_transfer_encoding` | Send, Receive | `7bit`, `8bit`, `binary`, `quoted-printable`, `base64` - default `binary` | `get/setContentTransferEncodingSend` | The `Content-Transfer-Encoding` of sent messages and of created MDNs. |
| `content_transfer_encoding_receive` | Receive | Same as above - default `binary` | `get/setContentTransferEncodingReceive` | The `Content-Transfer-Encoding` assumed for a received message that has no such header. Since v2.2.0. |
| `protocol` | - | `as2` | `get/setProtocol` | Not evaluated by phase2. Contained in the example configurations for historical reasons only. |

#### Signing, encryption and compression

| Attribute | Side | Values and default | Java accessor | Description |
|-----------|------|--------------------|---------------|-------------|
| `sign` | Send, Receive | See [signing algorithms](#signing-algorithms), not set by default | `get/setSigningAlgorithm` | Send: the algorithm to sign messages with. If not set, messages are not signed. Receive: used to calculate the MIC if the sender did not request a MIC algorithm. |
| `encrypt` | Send | See [encryption algorithms](#encryption-algorithms), not set by default | `get/setEncryptAlgorithm` | The algorithm to encrypt messages with. If not set, messages are not encrypted. |
| `compression_type` | Send | `zlib`, not set by default | `get/setCompressionType` | The compression to apply. If not set, messages are not compressed. Since v2.1.0. |
| `compression_mode` | Send | `compress-before-signing` (default), `compress-after-signing` | `get/setCompressionMode`, `setCompressionModeCompressBeforeSigning`, `setCompressionModeCompressAfterSigning` | Whether to compress before or after signing. Only used if `compression_type` is set. Since v2.1.0. |
| `sign_include_cert_in_body_part` | Send, Receive | `true` / `false`, session default | `get/setIncludeCertificateInSignedContent` | Whether the signing certificate is included in signed messages and signed MDNs. Since v2.2.0. |
| `verify_use_cert_in_body_part` | Send, Receive | `true` / `false`, session default | `get/setVerifyUseCertificateInBodyPart` | Whether a certificate contained in a signed message or MDN is used for verification (`true`), or always the certificate from the partnership (`false`). Since v2.2.0. |
| `rfc3851_micalgs` | Send, Receive | `true` / `false`, default `false` | `is/setRFC3851MICAlgs` | Use the old RFC 3851 MIC algorithm names (e.g. `sha1`) instead of the RFC 5751 names (e.g. `sha-1`). Since v2.2.7. |
| `remove_cms_algorithm_protect_attr` | Send, Receive | `true` / `false`, default `false` | `is/setRemoveCmsAlgorithmProtect` | Remove the CMS attribute "AlgorithmProtect" when signing messages and MDNs. Required e.g. for IBM Sterling. Since v4.10.1. |
| `additional_decrypt_x509_aliases` | Receive | Comma separated list of aliases | `getAllAdditionalDecryptX509Aliases`, `setAdditionalDecryptX509Aliases` | Further key aliases that are tried in order, if decrypting a received message with the receiver `x509_alias` fails. Allows e.g. a certificate rollover. Requires a certificate factory that implements `IAliasedCertificateFactory` (all built-in ones do), otherwise it is ignored with a warning. Since v6.3.0. |

#### Work-arounds for non-compliant partners

These attributes ignore what the `Content-Type` of a received message claims. All of them are "`true` only" and were added in v2.2.0.

| Attribute | Side | Java accessor | Description |
|-----------|------|---------------|-------------|
| `force_decrypt` | Receive | `is/setForceDecrypt` | Decrypt a received message even if it claims not to be encrypted. |
| `disable_decrypt` | Receive | `is/setDisableDecrypt` | Do not decrypt a received message even if it claims to be encrypted. |
| `force_verify` | Send, Receive | `is/setForceVerify` | Verify the signature of a received message or MDN even if it claims not to be signed. |
| `disable_verify` | Send, Receive | `is/setDisableVerify` | Do not verify the signature of a received message or MDN even if it claims to be signed. |
| `disable_decompress` | Receive | `is/setDisableDecompress` | Do not decompress a received message even if it claims to be compressed. |

### Algorithm values

The values are case insensitive.

#### Signing algorithms

Defined in `com.helger.phase2.crypto.ECryptoAlgorithmSign`:
* RFC 5751 names: `md5`, `sha-1`, `sha-224`, `sha-256`, `sha-384`, `sha-512`
* Alternative names: `sha2_224`, `sha2_256`, `sha2_384`, `sha2_512`
* RSASSA-PSS: `rsassa-pss-sha-224`, `rsassa-pss-sha-256`, `rsassa-pss-sha-384`, `rsassa-pss-sha-512`, `rsassa-pss-sha3-224`, `rsassa-pss-sha3-256`, `rsassa-pss-sha3-384`, `rsassa-pss-sha3-512`
* ECDSA (requires an EC key): `ecdsa-sha-224`, `ecdsa-sha-256`, `ecdsa-sha-384`, `ecdsa-sha-512`
* Deprecated RFC 3851 names: `rsa-md5`, `rsa-sha1`, `sha1`, `sha256`, `sha384`, `sha512`

#### Encryption algorithms

Defined in `com.helger.phase2.crypto.ECryptoAlgorithmCrypt`:
`3des`, `cast5`, `idea`, `rc2`, `aes128-cbc`, `aes192-cbc`, `aes256-cbc`, `aes128-gcm`, `aes192-gcm`, `aes256-gcm`

### Placeholders

`subject` and `mdnsubject` may contain placeholders of the message in the form `$<area>.<name>$`:
* `$sender.<id>$` and `$receiver.<id>$` - a sender or receiver ID, e.g. `$sender.as2_id$`
* `$attributes.<name>$` - a message attribute
* `$headers.<name>$` - a message header, e.g. `$headers.message-id$`
* `$content-disposition.filename$` - the file name from the `Content-Disposition` header

`messageid` uses the prefix `msg.` for these (e.g. `$msg.sender.as2_id$`) and additionally supports
* `$date.<pattern>$` - the current date and time, e.g. `$date.uuuuMMdd$`
* `$rand.<digits>$` - a random number with as many digits as given, e.g. `$rand.1234$`

To get a literal `$`, use `$$`.

### MongoDB partnership factory

**Note:** this is not part of `phase2-lib` but of the separate module **`phase2-partnership-mongodb`** (Maven artefact `com.helger.phase2:phase2-partnership-mongodb`). See [[phase2-partnership-mongodb|Submodule phase2‐partnership‐mongodb]].

`com.helger.phase2.partner.mongodb.MongoDBPartnershipFactory` stores each partnership as one document in a MongoDB collection. The IDs and attributes are the same as described above. The document structure is:

```json
{
  "name": "OpenAS2A-OpenAS2B",
  "sender-ids": {
    "as2_id": "OpenAS2A",
    "x509_alias": "OpenAS2A_alias",
    "email": "as2@example.org"
  },
  "receiver-ids": {
    "as2_id": "OpenAS2B",
    "x509_alias": "OpenAS2B_alias"
  },
  "attributes": {
    "as2_url": "http://localhost:10080",
    "sign": "sha-256",
    "encrypt": "aes256-cbc"
  }
}
```

Details:
* The factory creates a unique index on `name`.
* `attributes` is optional. All values are read as strings (via `toString()`).
* There is no separate `partner` concept - the IDs are stored directly in each partnership.
* A partnership is looked up by name first, then by matching all sender and receiver IDs.
* If no partnership matches, the IDs are matched the other way around (sender as receiver and vice versa). If that matches, a partnership named `<name>-inverse` is created, which contains only the swapped `as2_id` and `x509_alias` values - **none of the attributes** are copied.
* Like the other factories, the `subject` attribute is applied to the message when the partnership is filled in.
