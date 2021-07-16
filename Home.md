## Requirements

| Name | Version |
|------|---------|
| terraform | ~> 1.0.0 |
| azurerm | 2.68.0 |

## Providers

| Name | Version |
|------|---------|
| azurerm | 2.68.0 |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| cache\_expiration\_time | How long the CDN endpoint will cache pages for. | `string` | `"00:00:10"` | no |
| cdn\_location | Location for the CDN profile and endpoint. | `string` | `"West Europe"` | no |
| endpoint | CDN endpoint name (XX.azureedge.net) | `any` | n/a | yes |
| location | Location for the resource group and storage account. | `string` | `"UK South"` | no |
| resource\_group\_name | The name of the resource group to store all resources in. | `string` | `"website-rg"` | no |
| sa\_replication\_type | The storage account replication type. Valid values are: LRS, ZRS, GRS, RA-GRS | `string` | `"LRS"` | no |
| storage\_account\_name | The name of the storage account, must be globaly unique. | `any` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| endpoint\_web\_url | n/a |
| storage\_account\_name | n/a |
| storage\_account\_web\_url | n/a |
