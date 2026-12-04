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

## Onde configurar cada política no Intune

Abra o [Centro de administração do Microsoft Intune](https://intune.microsoft.com/) e siga o destino indicado no índice abaixo. Os nomes de menu em inglês ajudam a localizar as opções no portal.

> [!IMPORTANT]
> Estes JSONs foram preparados para versionamento. Eles mantêm a estrutura da extração, com `Policy` e, quando presente, `settings`. O portal oferece importação para JSON nativo do catálogo, e a aceitação dos arquivos deste repositório não foi testada no Intune. Use o JSON como referência para recriar a política quando o portal não aceitar o arquivo ou não oferecer importação para aquele perfil.

| Destino | Caminho no portal |
| --- | --- |
| **Catálogo de configurações** | **Devices → Manage devices → Configuration → Create**. Use **Import policy** com um JSON nativo aceito pelo portal. Para os arquivos deste repositório, use **New policy → Windows 10 and later → Settings catalog** e reproduza as configurações de `settings` se o formato não for aceito. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/index) |
| **Conformidade** | **Devices → Manage devices → Compliance → Create policy**. Selecione **Windows 10 and later** ou **Android Enterprise → Personally-owned work profile**, conforme o arquivo. Reproduza os valores de `Policy` em **Compliance settings**. O upload disponível em **Custom Compliance** exige um arquivo de regras próprio. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-security/compliance/create-policy) |
| **Windows — OMA-URI** | **Devices → Manage devices → Configuration → Create → New policy → Windows 10 and later → Templates → Custom**. Adicione os itens de `Policy.omaSettings` individualmente, incluindo tipo e valor aplicáveis. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-custom-settings) |
| **Windows — certificado confiável** | **Devices → Manage devices → Configuration → Create → New policy → Windows 10 and later → Templates → Trusted certificate**. Use o certificado raiz aprovado para o tenant de destino. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/certificates/trusted-root-profiles) |
| **Windows — Wi-Fi** | **Devices → Manage devices → Configuration → Create → New policy → Windows 10 and later → Templates → Wi-Fi**. Informe o SSID e os parâmetros de autenticação do destino. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-wifi) |
| **Android Enterprise — restrições** | **Devices → Manage devices → Configuration → Create → New policy → Android Enterprise → Templates**. Escolha **Device restrictions** para o modo de inscrição aplicável e compare os valores de `Policy` com as opções disponíveis. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-device-restrictions) |
| **Endpoint Security** | **Endpoint security → categoria → Create Policy**. O índice abaixo indica a categoria e o perfil correspondentes ao `Policy.templateReference` de cada arquivo. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security-policy) |
| **Otimização de entrega** | **Devices → Manage devices → Configuration → Create → New policy → Windows 10 and later → Templates → Delivery Optimization**. [Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-delivery-optimization-windows) |
| **Autopilot — preparação** | **Devices → Windows → Enrollment → Windows Autopilot device preparation → Device preparation policies → Create**. Selecione o fluxo correspondente à inscrição pretendida e confirme os aplicativos e grupos no destino. [Microsoft Learn](https://learn.microsoft.com/en-us/autopilot/device-preparation/tutorial/user-driven/entra-join-autopilot-policy) |

Antes de atribuir, substitua `REVIEW_REQUIRED` por valores aprovados no tenant de destino, confira a plataforma e revise os grupos. Após a criação, valide a política com um grupo piloto.

## Índice por finalidade

### Conformidade de dispositivos

| Política | Destino no Intune |
| --- | --- |
| [Conformidade Android Enterprise — dispositivos pessoais](policies/DeviceCompliance/conformidade-android-enterprise-dispositivos-pessoais.json) | Conformidade → Android Enterprise |
| [Conformidade Windows 10 e 11 — dispositivos corporativos](policies/DeviceCompliance/conformidade-windows-10-e-11-dispositivos-corporativos.json) | Conformidade → Windows 10 and later |

### Configuração de dispositivos

| Política | Destino no Intune |
| --- | --- |
| [AppLocker — bloqueio de execução do Python](policies/DeviceConfiguration/applocker-bloqueio-de-execucao-do-python.json) | Windows — OMA-URI |
| [Certificado para VPN](policies/DeviceConfiguration/certificado-para-vpn.json) | Windows — certificado confiável |
| [Onboarding de DLP](policies/DeviceConfiguration/onboarding-de-dlp.json) | Windows — OMA-URI |
| [Configuração de dispositivos móveis corporativos](policies/DeviceConfiguration/configuracao-de-dispositivos-moveis-corporativos.json) | Android Enterprise — restrições |
| [Configuração de Wi-Fi corporativo](policies/DeviceConfiguration/configuracao-de-wi-fi-corporativo.json) | Windows — Wi-Fi |

### Settings Catalog e Endpoint Security

| Política | Destino no Intune |
| --- | --- |
| [Administradores locais — equipe de suporte](policies/SettingsCatalog-EndpointSecurity/administradores-locais-equipe-de-suporte.json) | Endpoint Security → Account protection → Local user group membership |
| [Imagem padrão da tela de bloqueio](policies/SettingsCatalog-EndpointSecurity/imagem-padrao-da-tela-de-bloqueio.json) | Catálogo de configurações |
| [Bloqueio de navegação anônima no Chrome e Edge](policies/SettingsCatalog-EndpointSecurity/bloqueio-de-navegacao-anonima-no-chrome-e-edge.json) | Catálogo de configurações |
| [Controle de aplicativos — Python](policies/SettingsCatalog-EndpointSecurity/controle-de-aplicativos-python.json) | Endpoint Security → App Control for Business |
| [CIS L1 — auditoria do Windows](policies/SettingsCatalog-EndpointSecurity/cis-l1-auditoria-do-windows.json) | Catálogo de configurações |
| [CIS L1 — bloqueio de dispositivo e Windows Hello for Business](policies/SettingsCatalog-EndpointSecurity/cis-l1-bloqueio-de-dispositivo-e-windows-hello-for-business.json) | Catálogo de configurações |
| [CIS L1 — Microsoft Defender](policies/SettingsCatalog-EndpointSecurity/cis-l1-microsoft-defender.json) | Catálogo de configurações |
| [CIS L1 — direitos de usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-direitos-de-usuario.json) | Catálogo de configurações |
| [CIS L1 — firewall do Windows](policies/SettingsCatalog-EndpointSecurity/cis-l1-firewall-do-windows.json) | Catálogo de configurações |
| [CIS L1 — componentes do Windows por usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-componentes-do-windows-por-usuario.json) | Catálogo de configurações |
| [CIS L1 — componentes do Windows por dispositivo](policies/SettingsCatalog-EndpointSecurity/cis-l1-componentes-do-windows-por-dispositivo.json) | Catálogo de configurações |
| [CIS L1 — Windows Spotlight, instalação de apps e Wi-Fi](policies/SettingsCatalog-EndpointSecurity/cis-l1-windows-spotlight-instalacao-de-apps-e-wi-fi.json) | Catálogo de configurações |
| [CIS L1 — opções de segurança local](policies/SettingsCatalog-EndpointSecurity/cis-l1-opcoes-de-seguranca-local.json) | Catálogo de configurações |
| [CIS L1 — protetor de tela e notificações no bloqueio](policies/SettingsCatalog-EndpointSecurity/cis-l1-protetor-de-tela-e-notificacoes-no-bloqueio.json) | Catálogo de configurações |
| [CIS L1 — câmera, apresentação de slides e Cortana no bloqueio](policies/SettingsCatalog-EndpointSecurity/cis-l1-camera-apresentacao-de-slides-e-cortana-no-bloqueio.json) | Catálogo de configurações |
| [CIS L1 — anexos, Windows Spotlight e privilégios do instalador](policies/SettingsCatalog-EndpointSecurity/cis-l1-anexos-windows-spotlight-e-privilegios-do-instalador.json) | Catálogo de configurações |
| [CIS L1 — otimização de entrega, Cortana e conteúdo de contas](policies/SettingsCatalog-EndpointSecurity/cis-l1-otimizacao-de-entrega-cortana-e-conteudo-de-contas.json) | Catálogo de configurações |
| [CIS L1 — seleção de rede na tela de entrada](policies/SettingsCatalog-EndpointSecurity/cis-l1-selecao-de-rede-na-tela-de-entrada.json) | Catálogo de configurações |
| [CIS L1 — aviso na tela de entrada](policies/SettingsCatalog-EndpointSecurity/cis-l1-aviso-na-tela-de-entrada.json) | Catálogo de configurações |
| [CIS L1 — serviços do sistema](policies/SettingsCatalog-EndpointSecurity/cis-l1-servicos-do-sistema.json) | Catálogo de configurações |
| [CIS L1 — segurança baseada em virtualização](policies/SettingsCatalog-EndpointSecurity/cis-l1-seguranca-baseada-em-virtualizacao.json) | Catálogo de configurações |
| [CIS L1 — Windows Hello for Business por usuário](policies/SettingsCatalog-EndpointSecurity/cis-l1-windows-hello-for-business-por-usuario.json) | Catálogo de configurações |
| [Windows Update — desativação de atualização automática](policies/SettingsCatalog-EndpointSecurity/windows-update-desativacao-de-atualizacao-automatica.json) | Catálogo de configurações |
| [Chrome e Edge — desativação das ferramentas de desenvolvedor](policies/SettingsCatalog-EndpointSecurity/chrome-e-edge-desativacao-das-ferramentas-de-desenvolvedor.json) | Catálogo de configurações |
| [Microsoft Defender Antivirus — configuração de desativação](policies/SettingsCatalog-EndpointSecurity/microsoft-defender-antivirus-configuracao-de-desativacao.json) | Catálogo de configurações |
| [Perfis de usuário — limpeza após 40 dias](policies/SettingsCatalog-EndpointSecurity/perfis-de-usuario-limpeza-apos-40-dias.json) | Catálogo de configurações |
| [Microsoft Purview — extensão de navegador](policies/SettingsCatalog-EndpointSecurity/microsoft-purview-extensao-de-navegador.json) | Catálogo de configurações |
| [PowerShell — política de execução RemoteSigned](policies/SettingsCatalog-EndpointSecurity/powershell-politica-de-execucao-remotesigned.json) | Catálogo de configurações |
| [Chrome e Edge — extensão de filtro web](policies/SettingsCatalog-EndpointSecurity/chrome-e-edge-extensao-de-filtro-web.json) | Catálogo de configurações |
| [Microsoft Edge — extensão de idiomas](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-extensao-de-idiomas.json) | Catálogo de configurações |
| [Microsoft Edge — Google como provedor de pesquisa](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-google-como-provedor-de-pesquisa.json) | Catálogo de configurações |
| [Microsoft Edge — restrições de perfis e contas](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-restricoes-de-perfis-e-contas.json) | Catálogo de configurações |
| [Microsoft Edge — configurações gerais](policies/SettingsCatalog-EndpointSecurity/microsoft-edge-configuracoes-gerais.json) | Catálogo de configurações |
| [CIS L1 — modelos administrativos de sistema do Windows 11](policies/SettingsCatalog-EndpointSecurity/cis-l1-modelos-administrativos-de-sistema-do-windows-11.json) | Catálogo de configurações |
| [Windows Update — otimização de entrega na rede local](policies/SettingsCatalog-EndpointSecurity/windows-update-otimizacao-de-entrega-na-rede-local.json) | Otimização de entrega |
| [BitLocker — criptografia de disco](policies/SettingsCatalog-EndpointSecurity/bitlocker-criptografia-de-disco.json) | Endpoint Security → Disk encryption → BitLocker |
| [Defender — redução da superfície de ataque e acesso a pastas](policies/SettingsCatalog-EndpointSecurity/defender-reducao-da-superficie-de-ataque-e-acesso-a-pastas.json) | Endpoint Security → Attack surface reduction → Attack Surface Reduction Rules |
| [Defender — regras de redução da superfície de ataque](policies/SettingsCatalog-EndpointSecurity/defender-regras-de-reducao-da-superficie-de-ataque.json) | Endpoint Security → Attack surface reduction → Attack Surface Reduction Rules |
| [Windows LAPS — rotação de senha local](policies/SettingsCatalog-EndpointSecurity/windows-laps-rotacao-de-senha-local.json) | Endpoint Security → Account protection → Local admin password solution (Windows LAPS) |
| [Tela de bloqueio — limite de inatividade](policies/SettingsCatalog-EndpointSecurity/tela-de-bloqueio-limite-de-inatividade.json) | Catálogo de configurações |
| [Papel de parede padrão do Windows](policies/SettingsCatalog-EndpointSecurity/papel-de-parede-padrao-do-windows.json) | Catálogo de configurações |
| [Windows Autopilot — Zero Touch](policies/SettingsCatalog-EndpointSecurity/windows-autopilot-zero-touch.json) | Autopilot — preparação |
