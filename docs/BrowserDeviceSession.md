# BrowserDeviceSession

The Google Messages web device a browser already registered (its key pair and tachyon token), captured by the UniLogin extension. Lets Unipile maintain the session without registering a new device, which Google now refuses without a browser attestation. Google builds the device records (mobile/browser) from the account on connect, so they are not part of this input.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**crypto_priv_key** | **str** | Base64 of the 32-byte P-256 private key the browser registered (localStorage crypto_priv_key). | 
**crypto_pub_key** | **str** | Base64 of the 65-byte uncompressed public key (localStorage crypto_pub_key). | 
**aes_key** | **str** | Base64 of the message AES key (g_crypto_msg_enc_key). | 
**hmac_key** | **str** | Base64 of the message HMAC key (g_crypto_msg_hmac). | 
**tachyon_token** | **str** | Base64 of the tachyon auth token (bg_tachyon_auth_token). | 
**dest_reg_id** | **str** | The phone&#39;s registration UUID (bg_tachyon_dest_registration_id). | 
**pairing_id** | **str** | The device registration UUID (bg_tachyon_registration_id). | 
**session_id** | **str** | The bugle session UUID (last_bugle_session_id). | [optional] 

## Example

```python
from unipile.models.browser_device_session import BrowserDeviceSession

# TODO update the JSON string below
json = "{}"
# create an instance of BrowserDeviceSession from a JSON string
browser_device_session_instance = BrowserDeviceSession.from_json(json)
# print the JSON string representation of the object
print(BrowserDeviceSession.to_json())

# convert the object into a dict
browser_device_session_dict = browser_device_session_instance.to_dict()
# create an instance of BrowserDeviceSession from a dict
browser_device_session_from_dict = BrowserDeviceSession.from_dict(browser_device_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


