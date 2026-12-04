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

- Os arquivos e os nomes internos das políticas descrevem a finalidade de cada configuração. Os títulos com CIS L1 mantêm a referência do material de origem.
- Atribuições, identificadores de grupos e de tenant, tags de escopo e metadados de exportação foram removidos. Os relatórios CSV ficaram fora do repositório.
- Textos e valores vinculados ao ambiente foram removidos ou substituídos pelo marcador `REVIEW_REQUIRED`.

## Reutilização

Use os JSONs como referência para revisão e versionamento. Resolva os marcadores `REVIEW_REQUIRED` e configure as atribuições no tenant de destino. Valide as políticas com um grupo piloto antes de ampliar o escopo.

## Índice por finalidade

### Conformidade de dispositivos

- [Conformidade Android Enterprise — dispositivos pessoais](policies/DeviceCompliance/conformidade-android-enterprise-dispositivos-pessoais.json)
- [Conformidade Windows 10 e 11 — dispositivos corporativos](policies/DeviceCompliance/conformidade-windows-10-e-11-dispositivos-corporativos.json)

### Configuração de dispositivos

- [AppLocker — bloqueio de execução do Python](policies/DeviceConfiguration/applocker-bloqueio-de-execucao-do-python.json)
- [Certificado para VPN](policies/DeviceConfiguration/certificado-para-vpn.json)
- [Onboarding de DLP](policies/DeviceConfiguration/onboarding-de-dlp.json)
- [Configuração de dispositivos móveis corporativos](policies/DeviceConfiguration/configuracao-de-dispositivos-moveis-corporativos.json)
- [Configuração de Wi-Fi corporativo](policies/DeviceConfiguration/configuracao-de-wi-fi-corporativo.json)

### Settings Catalog e Endpoint Security

- [Administradores locais — equipe de suporte](policies/SettingsCatalog-EndpointSecurity/administradores-locais-equipe-de-suporte.json)
- [Imagem padrão da tela de bloqueio](policies/SettingsCatalog-EndpointSecurity/imagem-padrao-da-tela-de-bloqueio.json)
- [Bloqueio de navegação anônima no Chrome e Edge](policies/SettingsCatalog-EndpointSecurity/bloqueio-de-navegacao-anonima-no-chrome-e-edge.json)
- [Controle de aplicativos — Python](policies/SettingsCatalog-EndpointSecurity/controle-de-aplicativos-python.json)
- [CIS L1 — auditoria do Windows](policies/SettingsCatalog-EndpointSecurity/cis-l1-auditoria-do-windows.json)
- [CIS L1 — bloqueio de dispositivo e Windows Hello for Business](policies/SettingsCatalog-EndpointSecurity/cis-l1-bloqueio-de-dispositivo-e-windows-hello-for-business.json)
- [CIS L1 — Microsoft Defender](policies/SettingsCatalog-EndpointSecurity/cis-l1-microsoft-defender.json)
- [CIS L1 — direitos de usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-direitos-de-usuario.json)
- [CIS L1 — firewall do Windows](policies/SettingsCatalog-EndpointSecurity/cis-l1-firewall-do-windows.json)
- [CIS L1 — componentes do Windows por usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-componentes-do-windows-por-usuario.json)
- [CIS L1 — componentes do Windows por dispositivo](policies/SettingsCatalog-EndpointSecurity/cis-l1-componentes-do-windows-por-dispositivo.json)
- [CIS L1 — Windows Spotlight, instalação de apps e Wi-Fi](policies/SettingsCatalog-EndpointSecurity/cis-l1-windows-spotlight-instalacao-de-apps-e-wi-fi.json)
- [CIS L1 — opções de segurança local](policies/SettingsCatalog-EndpointSecurity/cis-l1-opcoes-de-seguranca-local.json)
- [CIS L1 — protetor de tela e notificações no bloqueio](policies/SettingsCatalog-EndpointSecurity/cis-l1-protetor-de-tela-e-notificacoes-no-bloqueio.json)
- [CIS L1 — câmera, apresentação de slides e Cortana no bloqueio](policies/SettingsCatalog-EndpointSecurity/cis-l1-camera-apresentacao-de-slides-e-cortana-no-bloqueio.json)
- [CIS L1 — anexos, Windows Spotlight e privilégios do instalador](policies/SettingsCatalog-EndpointSecurity/cis-l1-anexos-windows-spotlight-e-privilegios-do-instalador.json)
- [CIS L1 — otimização de entrega, Cortana e conteúdo de contas](policies/SettingsCatalog-EndpointSecurity/cis-l1-otimizacao-de-entrega-cortana-e-conteudo-de-contas.json)
- [CIS L1 — seleção de rede na tela de entrada](policies/SettingsCatalog-EndpointSecurity/cis-l1-selecao-de-rede-na-tela-de-entrada.json)
- [CIS L1 — aviso na tela de entrada](policies/SettingsCatalog-EndpointSecurity/cis-l1-aviso-na-tela-de-entrada.json)
- [CIS L1 — serviços do sistema](policies/SettingsCatalog-EndpointSecurity/cis-l1-servicos-do-sistema.json)
- [CIS L1 — segurança baseada em virtualização](policies/SettingsCatalog-EndpointSecurity/cis-l1-seguranca-baseada-em-virtualizacao.json)
- [CIS L1 — Windows Hello for Business por usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-windows-hello-for-business-por-usuario.json)
- [Windows Update — desativação de atualização automática](policies/SettingsCatalog-EndpointSecurity/windows-update-desativacao-de-atualizacao-automatica.json)
- [Chrome e Edge — desativação das ferramentas de desenvolvedor](policies/SettingsCatalog-EndpointSecurity/chrome-e-edge-desativacao-das-ferramentas-de-desenvolvedor.json)
- [Microsoft Defender Antivirus — configuração de desativação](policies/SettingsCatalog-EndpointSecurity/microsoft-defender-antivirus-configuracao-de-desativacao.json)
- [Perfis de usuário — limpeza após 40 dias](policies/SettingsCatalog-EndpointSecurity/perfis-de-usuario-limpeza-apos-40-dias.json)
- [Microsoft Purview — extensão de navegador](policies/SettingsCatalog-EndpointSecurity/microsoft-purview-extensao-de-navegador.json)
- [PowerShell — política de execução RemoteSigned](policies/SettingsCatalog-EndpointSecurity/powershell-politica-de-execucao-remotesigned.json)
- [Chrome e Edge — extensão de filtro web](policies/SettingsCatalog-EndpointSecurity/chrome-e-edge-extensao-de-filtro-web.json)
- [Microsoft Edge — extensão de idiomas](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-extensao-de-idiomas.json)
- [Microsoft Edge — Google como provedor de pesquisa](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-google-como-provedor-de-pesquisa.json)
- [Microsoft Edge — restrições de perfis e contas](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-restricoes-de-perfis-e-contas.json)
- [Microsoft Edge — configurações gerais](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-configuracoes-gerais.json)
- [CIS L1 — modelos administrativos de sistema do Windows 11](policies/SettingsCatalog-EndpointSecurity/cis-l1-modelos-administrativos-de-sistema-do-windows-11.json)
- [Windows Update — otimização de entrega na rede local](policies/SettingsCatalog-EndpointSecurity/windows-update-otimizacao-de-entrega-na-rede-local.json)
- [BitLocker — criptografia de disco](policies/SettingsCatalog-EndpointSecurity/bitlocker-criptografia-de-disco.json)
- [Defender — redução da superfície de ataque e acesso a pastas](policies/SettingsCatalog-EndpointSecurity/defender-reducao-da-superficie-de-ataque-e-acesso-a-pastas.json)
- [Defender — regras de redução da superfície de ataque](policies/SettingsCatalog-EndpointSecurity/defender-regras-de-reducao-da-superficie-de-ataque.json)
- [Windows LAPS — rotação de senha local](policies/SettingsCatalog-EndpointSecurity/windows-laps-rotacao-de-senha-local.json)
- [Tela de bloqueio — limite de inatividade](policies/SettingsCatalog-EndpointSecurity/tela-de-bloqueio-limite-de-inatividade.json)
- [Papel de parede padrão do Windows](policies/SettingsCatalog-EndpointSecurity/papel-de-parede-padrao-do-windows.json)
- [Windows Autopilot — Zero Touch](policies/SettingsCatalog-EndpointSecurity/windows-autopilot-zero-touch.json)
