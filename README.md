# Intune Hardening Policies

Repositório privado para revisar e versionar políticas exportadas do Microsoft Intune.

## Inventário versionado

| Categoria | Políticas |
| --- | ---: |
| [Settings Catalog e Endpoint Security](policies/SettingsCatalog-EndpointSecurity/) | 42 |
| [Device Configuration](policies/DeviceConfiguration/) | 5 |
| [Device Compliance](policies/DeviceCompliance/) | 2 |
| **Total** | **49** |

Exportação de **4 de dezembro de 2026**. Os arquivos incluem diferentes plataformas. Confira o tipo da política e as configurações antes de reutilizá-la.

## Preparação das cópias

- Os arquivos e nomes de política foram padronizados por categoria e número.
- Atribuições, identificadores de grupos e de tenant, tags de escopo e metadados de exportação foram removidos. Os relatórios CSV ficaram fora do repositório.
- Textos e valores vinculados ao ambiente foram removidos ou substituídos pelo marcador `REVIEW_REQUIRED`.

## Reutilização

Use os JSONs como referência para revisão e versionamento. Resolva os marcadores `REVIEW_REQUIRED` e configure as atribuições no tenant de destino. Valide as políticas com um grupo piloto antes de ampliar o escopo.
