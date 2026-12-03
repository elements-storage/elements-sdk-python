# BootstrapData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**public_parameters** | [**PublicParameters**](PublicParameters.md) |  | 
**known_users** | **[str]** | This is a legacy placeholder field for compatibility with previous SDK versions. It is always an empty array. | [readonly] 
**known_emails** | **[str]** |  | 
**impersonation_active** | **bool** |  | 
**one_time_access_token_active** | **bool** |  | 
**debug** | **bool** |  | 
**version** | [**ElementsVersion**](ElementsVersion.md) |  | 
**client_os** | **str** |  | 
**session_id** | **str** |  | 
**cloud_connections** | [**[CloudConnection]**](CloudConnection.md) |  | 
**events** | [**[Event]**](Event.md) |  | 
**sentry_config** | **{str: (str, none_type)}** |  | 
**has_wan_networks** | **bool** |  | 
**task_meta** | [**{str: (TaskType,)}**](TaskType.md) |  | 
**scanner_metadata_schema** | **[{str: (bool, date, datetime, dict, float, int, list, str, none_type)}]** |  | 
**media_root_permissions** | [**[MediaRootPermission]**](MediaRootPermission.md) |  | 
**user_storage_values** | **{str: (str, none_type)}** |  | 
**saml_providers** | [**[SAMLProviderMini]**](SAMLProviderMini.md) |  | 
**settings** | [**PublicSettings**](PublicSettings.md) |  | 
**kibana_enabled** | **bool** |  | 
**system_name** | **str** |  | 
**instance_id** | **str** | This instance&#39;s stable identifier (UUID). | 
**stream_proxy_url_prefix** | **str** |  | 
**licensing_server_url** | **str, none_type** | Base URL of the ELEMENTS licensing server (offline activation). | 
**service_certificate** | [**ServiceCertificateStatus**](ServiceCertificateStatus.md) |  | 
**has_password_policy** | **bool** |  | 
**has_filesystem_events** | **bool** |  | 
**cluster_node_ips** | **[str]** |  | 
**is_panel** | **bool** |  | 
**is_valet_possible** | **bool** |  | 
**av1_hwaccel_enabled** | **bool** |  | 
**current_node** | [**StorageNode**](StorageNode.md) |  | [optional] 
**license** | [**License**](License.md) |  | [optional] 
**parameter_values** | [**Parameters**](Parameters.md) |  | [optional] 
**identity_value** | [**ElementsUserDetail**](ElementsUserDetail.md) |  | [optional] 
**identity_value_from_cookie_session** | [**ElementsUserMiniWithAvatar**](ElementsUserMiniWithAvatar.md) |  | [optional] 
**active_saml_provider** | [**SAMLProviderMini**](SAMLProviderMini.md) |  | [optional] 
**tasks_summary** | [**TasksSummary**](TasksSummary.md) |  | [optional] 

[[Back to Model list]](../#documentation-for-models) [[Back to API list]](../#documentation-for-api-endpoints) [[Back to README]](../)


