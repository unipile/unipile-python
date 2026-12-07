# LinkNewAccountConfigGlobal

Configuration applied to all providers

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**login_hint** | **str** | If your application knows which user is trying to authenticate, it can use this parameter to provide a hint to the Hosted Auth. It uses the hint to simplify the login flow either by prefilling the email / username / phone number field in the authentication forms. | [optional] 
**allow_user_agent_override** | **bool** | If true, users can optionally enter a custom browser user agent in Hosted Auth when linking a new account with a supported provider using password or cookie authentication. This option has no effect on reconnection links and is not available with UniLogin. A supplied value replaces the usual browser user agent. Leaving the field empty preserves the existing behavior. | [optional] [default to False]
**allow_user_proxy_override** | **bool** | If true, the Hosted Auth UI will show a field where the user can provide their own proxy settings. When filled, the user-defined proxy takes precedence over any custom_proxy defined in the configuration and over automatic proxy detection (if the provider supports it). | [optional] [default to False]
**allow_user_country_override** | **bool** | If true, the Hosted Auth UI will allow the user to manually select a country where Unipile offers automatic proxies for the provider. A proxy may still be temporarily unavailable in the selected country. This selection overrides the detected country and any auto_proxy_config value. Note: if a custom_proxy is explicitly configured for a provider, this option has no effect for that provider (no country selection will be shown). | [optional] [default to False]
**wait_initial_sync** | **bool** | When true, the hosted authentication will wait for the initial sync to complete before redirecting. Only supported for providers with initial sync capability (whatsapp and imap). After authentication succeeds, the session can only poll the linked account for up to 24 hours, independently of the original link expiration, and cannot authenticate another account. | [optional] [default to False]

## Example

```python
from unipile.models.link_new_account_config_global import LinkNewAccountConfigGlobal

# TODO update the JSON string below
json = "{}"
# create an instance of LinkNewAccountConfigGlobal from a JSON string
link_new_account_config_global_instance = LinkNewAccountConfigGlobal.from_json(json)
# print the JSON string representation of the object
print(LinkNewAccountConfigGlobal.to_json())

# convert the object into a dict
link_new_account_config_global_dict = link_new_account_config_global_instance.to_dict()
# create an instance of LinkNewAccountConfigGlobal from a dict
link_new_account_config_global_from_dict = LinkNewAccountConfigGlobal.from_dict(link_new_account_config_global_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


