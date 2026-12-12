# 🔗 Laboratório AZ-104 | Módulo 04 — Intersite Connectivity (Hub-and-Spoke, NVA, Service Endpoint e Private Endpoint)

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AZ-104](https://img.shields.io/badge/AZ--104-M%C3%B3dulo%2004-blue?style=for-the-badge)
![Networking](https://img.shields.io/badge/Tema-Virtual%20Networking-5E5E5E?style=for-the-badge)
![Private Endpoint](https://img.shields.io/badge/Private%20Endpoint-Azure%20Files-107C10?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo%20%26%20Limpo%20(FinOps)-success?style=for-the-badge)
![Author](https://img.shields.io/badge/GitHub-FerTerminador17-181717?style=for-the-badge&logo=github)

> ## 📌 Para quem é este documento
> Este laboratório foi documentado para que **qualquer pessoa possa acompanhar do começo ao fim, estudar e aprender** — quem está se preparando para o **AZ-104**, ou eu mesmo no futuro, caso queira lembrar *o que fiz, por que fiz e como fiz*.
>
> Cada conceito é explicado **antes** de ser usado. Cada etapa mostra **a tela real** (as 20 imagens da pasta `evidencias/`), os **comandos** e o **resultado esperado**, além dos **cuidados** e **erros** que aparecem no caminho. Não é necessário conhecer o assunto previamente.

| | |
|---|---|
| **Autor** | Erlan Fernando — [@FerTerminador17](https://github.com/FerTerminador17) |
| **Executado em** | Dezembro/2026 |
| **Certificação** | Microsoft Certified: Azure Administrator Associate (**AZ-104**) — Módulo 04: *Implement Intersite Connectivity* |
| **Resource Group** | `rg-az104-mod04` (tag `Empresa : Slytech`) |
| **Ferramentas** | Portal do Azure, Azure Cloud Shell (PowerShell), RDP e Windows PowerShell dentro das VMs |
| **Tempo para refazer** | 4 a 6 horas, seguindo este guia |

---

## 📚 Sumário

1. [Como usar este documento](#1-como-usar-este-documento)
2. [Objetivo e cenário](#2-objetivo-e-cenário)
3. [Conceitos explicados do zero](#3-conceitos-explicados-do-zero)
4. [Arquitetura da solução](#4-arquitetura-da-solução)
5. [Inventário completo do ambiente](#5-inventário-completo-do-ambiente)
6. [Pré-requisitos](#6-pré-requisitos)
7. [Passo a passo detalhado com evidências](#7-passo-a-passo-detalhado-com-evidências)
   - [Bloco 1 — Redes virtuais e sub-redes](#bloco-1--redes-virtuais-e-sub-redes)
   - [Bloco 2 — Máquinas virtuais](#bloco-2--máquinas-virtuais)
   - [Bloco 3 — VNet Peering (regional e global)](#bloco-3--vnet-peering-regional-e-global)
   - [Bloco 4 — Rotas personalizadas (UDR) e NVA](#bloco-4--rotas-personalizadas-udr-e-nva)
   - [Bloco 5 — Service Endpoint para o Storage](#bloco-5--service-endpoint-para-o-storage)
   - [Bloco 6 — Private Endpoint e Private DNS](#bloco-6--private-endpoint-e-private-dns)
   - [Bloco 7 — Limpeza (FinOps)](#bloco-7--limpeza-finops)
8. [Resultados dos testes](#8-resultados-dos-testes)
9. [Comandos PowerShell utilizados](#9-comandos-powershell-utilizados)
10. [Erros comuns e como resolver](#10-erros-comuns-e-como-resolver)
11. [Lições aprendidas (foco no AZ-104)](#11-lições-aprendidas-foco-no-az-104)
12. [Próximos passos](#12-próximos-passos)
13. [Glossário](#13-glossário)
14. [Estrutura do repositório](#14-estrutura-do-repositório)

---

## 1. Como usar este documento

| Se você… | Leia… |
|----------|-------|
| **Nunca mexeu com redes no Azure** | Seções **2, 3 e 4** (cenário, conceitos e desenho), depois acompanhe a seção 7 olhando as imagens. |
| **Quer refazer o laboratório** | Seções **5, 6 e 7** (inventário, pré-requisitos e passo a passo) e a seção **9** (comandos). |
| **Está estudando para o AZ-104** | Seção **11** (lições para a prova). |
| **Quer lembrar um detalhe** | Use o sumário: cada bloco é independente. |
| **Encontrou um erro** | Vá direto à seção **10**. |

**Convenções:**
- `texto assim` = nome de recurso, comando ou valor exato.
- 📸 **Evidência** = print real do laboratório, na pasta `evidencias/`.
- 💡 **Dica** = ajuda ou atalho. ⚠️ **Atenção** = custo, segurança ou erro frequente.

---

## 2. Objetivo e cenário

A empresa fictícia **Slytech** tem três redes que precisam conversar entre si e acessar um **compartilhamento de arquivos (Azure Files)** **sem expor o storage na internet**:

- uma rede **central** (hub), onde ficam os serviços compartilhados;
- uma rede de **desenvolvimento** (`vnet-dev`), na mesma região do hub;
- uma rede de **homologação** (`vnet-hml`), em **outra região** (EUA).

**O que o laboratório prova, em 5 etapas:**

1. **VNet Peering** regional (hub ↔ dev) e global (hub ↔ hml).
2. **Roteamento customizado (UDR)** para que o tráfego entre dev e hml **passe por uma NVA** (Network Virtual Appliance) no hub — já que o peering **não é transitivo**.
3. **Service Endpoint** `Microsoft.Storage` nas sub-redes, para restringir o acesso ao storage.
4. **Private Endpoint** + **Private DNS Zone** para acessar o Azure Files por um **IP privado** (`10.1.2.4`), com o **acesso público desabilitado**.
5. **Limpeza completa** do Resource Group para custo zero.

---

## 3. Conceitos explicados do zero

### 3.1 Região, VNet e sub-rede
- **VNet** é a sua rede privada no Azure. Seu endereçamento é escrito em **CIDR** (ex.: `10.1.0.0/16`).
- Ela é dividida em **sub-redes** (ex.: `10.1.0.0/24`). O Azure **reserva 5 IPs** em cada sub-rede.
- Para VNets fazerem peering, **os intervalos de IP não podem se sobrepor**. Aqui: `10.0.0.0/16` (hml), `10.1.0.0/16` (hub) e `10.2.0.0/16` (dev).
- 💡 O nome de uma sub-rede só precisa ser único **dentro da VNet**. Por isso existe `snet-brazilsouth-2` no hub **e** no dev.

### 3.2 Hub-and-Spoke
Um **hub** central concentra serviços (NVA, endpoints privados) e **spokes** se conectam a ele.

### 3.3 VNet Peering regional e global
- **Regional:** VNets na mesma região (hub ↔ dev, ambas em Brazil South).
- **Global:** VNets em regiões diferentes (hub ↔ hml: Brazil South ↔ East US).
- O tráfego vai pelo **backbone privado da Microsoft**.
- O peering é criado **nos dois sentidos** e **não é transitivo**: `dev ↔ hub` e `hml ↔ hub` **não** fazem `dev ↔ hml`.
- ⚠️ Peering global **cobra pelo tráfego** entre regiões.
- **`Allow forwarded traffic`:** permite que a VNet **receba tráfego que não nasceu na VNet remota** (por exemplo, o que a NVA encaminha de outra rede). É essencial para o roteamento via NVA.

### 3.4 Rota definida pelo usuário (UDR) e NVA
- **Route Table:** sobrescreve as rotas padrão do Azure.
- **Next hop `VirtualAppliance`:** envia o tráfego para o IP de um equipamento virtual (a **NVA**), que o repassa adiante.
- A NVA precisa de **IP forwarding** habilitado **na NIC (Azure)** *e* **no sistema operacional**, senão descarta pacotes que não são dela.

### 3.5 Service Endpoint
Estende a **identidade da sub-rede** até o serviço (ex.: Storage) pelo backbone da Microsoft. O storage **continua com endereço público**; o firewall dele passa a aceitar tráfego **vindo de sub-redes específicas**.
- `Microsoft.Storage` → mesma região (e a região pareada).
- `Microsoft.Storage.Global` → storage de **qualquer região**.

### 3.6 Private Endpoint
Cria uma **NIC com IP privado** (aqui `10.1.2.4`) dentro da sua VNet, ligada a **um recurso específico** (o Azure Files). O acesso passa a ser por esse IP. Combinado com **Public network access: Disabled**, o storage **deixa de ser alcançável pela internet**.

| | Service Endpoint | Private Endpoint |
|---|---|---|
| IP usado | Público do serviço | **Privado** na sua VNet |
| Acesso público do storage | Continua existindo (com firewall) | Pode ser **desabilitado** |
| Alcance | Toda a conta/serviço | **Um recurso específico** |
| DNS | Sem mudança | Exige **Private DNS Zone** |

### 3.7 Private DNS Zone (`privatelink`)
Para o nome `storage104mod.file.core.windows.net` resolver para o **IP privado**, existe a zona `privatelink.file.core.windows.net`. O DNS público devolve um **CNAME** para `storage104mod.privatelink.file.core.windows.net`, e a zona privada (vinculada às VNets) responde com o **registro A `10.1.2.4`**.

### 3.8 Ferramentas de diagnóstico usadas
- **Effective routes** (rotas efetivas da NIC): mostra as rotas que realmente valem.
- **`tracert`:** lista os saltos até o destino (prova **por onde** o pacote passou).
- **`Test-NetConnection -Port`:** testa se uma porta TCP está acessível.
- **`Resolve-DnsName`:** mostra como um nome é resolvido.

### 3.9 FinOps
Controle de custos: VMs, IPs públicos, peering global e **file shares provisionados** geram cobrança mesmo sem uso. **Sempre apagar o ambiente ao final.**

---

## 4. Arquitetura da solução

```text
                 +---------------------------------------------------------+
                 |        HUB: vnet-hub (Brazil South) 10.1.0.0/16         |
                 |  snet-brazilsouth-2  10.1.0.0/24                        |
                 |    [VM] srv-nva  10.1.0.4  (IP forwarding = True)       |
                 |  sub-hub01           10.1.1.0/24                        |
                 |  sub-pvtendp         10.1.2.0/24                        |
                 |    [PE] pvt-storage-files  10.1.2.4  ---> storage104mod |
                 +-------------------+-------------------+-----------------+
                                     |                   |
         Peering REGIONAL            |                   |        Peering GLOBAL
         (Brazil South)              |                   |    (Brazil South <-> East US)
                                     |                   |
        +----------------------------v--+             +--v-----------------------------+
        | SPOKE 1: vnet-dev (Brazil S.) |             | SPOKE 2: vnet-hml (East US)    |
        | 10.2.0.0/16                   |             | 10.0.0.0/16                    |
        |  snet-brazilsouth-2 10.2.0.0/24             |  sub-hml01 10.0.1.0/24         |
        |    [VM] srv-dev01  10.2.0.4   |             |    [VM] vm-win01  10.0.1.4     |
        |  sub-dev01          10.2.1.0/24             |  sub-hml02 10.0.2.0/24         |
        |  Route table: rt-dev          |             |    [VM] vm-win02  10.0.2.4     |
        |   10.0.0.0/16 -> 10.1.0.4     |             |  Route table: rt-hml           |
        |  Service Endpoint: Storage    |             |   10.2.0.0/16 -> 10.1.0.4      |
        +-------------------------------+             |  Service Endpoint: Storage.Global
                                                      +--------------------------------+

   Fluxo dev <-> hml:  srv-dev01 --(rt-dev)--> srv-nva (10.1.0.4) --> vm-win01/vm-win02
   Acesso ao storage:  VMs --> storage104mod.file.core.windows.net
                       --> CNAME privatelink --> 10.1.2.4 (Private Endpoint)
```

```mermaid
flowchart LR
    HUB["vnet-hub (Brazil South)<br/>10.1.0.0/16<br/>srv-nva 10.1.0.4<br/>PE 10.1.2.4"]
    DEV["vnet-dev (Brazil South)<br/>10.2.0.0/16<br/>srv-dev01 10.2.0.4"]
    HML["vnet-hml (East US)<br/>10.0.0.0/16<br/>vm-win01 / vm-win02"]
    ST[("storage104mod<br/>Azure Files share az104")]

    DEV <-->|"Peering regional"| HUB
    HML <-->|"Peering global"| HUB
    DEV -. "rt-dev: 10.0.0.0/16 via 10.1.0.4" .-> HUB
    HML -. "rt-hml: 10.2.0.0/16 via 10.1.0.4" .-> HUB
    HUB -->|"Private Endpoint"| ST
```

---

## 5. Inventário completo do ambiente

### 5.1 Redes e sub-redes

| VNet | Região | Espaço | Sub-rede | Prefixo | Service Endpoint | Route Table |
|------|--------|--------|----------|---------|------------------|-------------|
| `vnet-hub` | Brazil South | `10.1.0.0/16` | `snet-brazilsouth-2` | `10.1.0.0/24` | — | — |
| `vnet-hub` | Brazil South | `10.1.0.0/16` | `sub-hub01` | `10.1.1.0/24` | — | — |
| `vnet-hub` | Brazil South | `10.1.0.0/16` | `sub-pvtendp` | `10.1.2.0/24` | — | — |
| `vnet-dev` | Brazil South | `10.2.0.0/16` | `snet-brazilsouth-2` | `10.2.0.0/24` | `Microsoft.Storage` | `rt-dev` |
| `vnet-dev` | Brazil South | `10.2.0.0/16` | `sub-dev01` | `10.2.1.0/24` | `Microsoft.Storage` | `rt-dev` |
| `vnet-hml` | East US | `10.0.0.0/16` | `sub-hml01` | `10.0.1.0/24` | `Microsoft.Storage.Global` | `rt-hml` |
| `vnet-hml` | East US | `10.0.0.0/16` | `sub-hml02` | `10.0.2.0/24` | — | `rt-hml` |

### 5.2 Máquinas virtuais
Todas: **Windows Server 2025 Datacenter: Azure Edition**, tamanho **`Standard_D2als_v7`**.

| VM | Região | VNet / sub-rede | IP privado | NIC | Observação |
|----|--------|-----------------|-----------|-----|-----------|
| `srv-nva` | Brazil South | `vnet-hub` / `snet-brazilsouth-2` | `10.1.0.4` (Dynamic) | `srv-nva93` | **IP forwarding: True**; NSG `srv-nva93-nsg` |
| `srv-dev01` | Brazil South | `vnet-dev` / `snet-brazilsouth-2` | `10.2.0.4` (Dynamic) | `srv-dev01406` | Usada para os testes de rota e de storage |
| `vm-win01` | East US | `vnet-hml` / `sub-hml01` | `10.0.1.4` (**Static**) | `vm-win0157` | Destino dos testes |
| `vm-win02` | East US | `vnet-hml` / `sub-hml02` | `10.0.2.4` (Dynamic) | `vm-win0283` | Destino dos testes |

### 5.3 Rotas, peerings e demais recursos

| Recurso | Detalhe |
|---------|---------|
| `rt-dev` | Rota `route-venthml`: `10.0.0.0/16` → `VirtualAppliance` `10.1.0.4`. Sub-redes: `sub-dev01` e `snet-brazilsouth-2` (da `vnet-dev`) |
| `rt-hml` | Rota `route-vnet`: `10.2.0.0/16` → `VirtualAppliance` `10.1.0.4`. Sub-redes: `sub-hml01` e `sub-hml02` |
| Peerings | `vnetdev01-to-vnethub`, `vnethub-to-vnetlocal` (hub ↔ dev); `vnethml-to-vnethub`, `vnethub-to-vnethml` (hub ↔ hml) |
| `storage104mod` | Storage account, Brazil South, `FileStorage`, `StandardV2_LRS`, **acesso público desabilitado** |
| `az104` | File share SMB (1024 GiB provisionados) |
| `pvt-storage-files` | Private Endpoint (`Approved` / `Auto-Approved`), NIC `pvt-storage-files-nic` = `10.1.2.4` |
| `privatelink.file.core.windows.net` | Private DNS zone, vinculada às 3 VNets |
| `slytech.dev` | Zona DNS privada interna do laboratório |
| Outros (vistos na janela de exclusão) | `asg-rdp`, `nsg-dev01`, `nsg-hml01`, `nsg-hub01`, `pip-vm-win02`, `rsv-azlab104-eastus` |

O Resource Group tinha **33 recursos visíveis** e **39 recursos no total** na hora da exclusão (os tipos ocultos, como links de VNet e extensões, só aparecem na janela de exclusão).

---

## 6. Pré-requisitos

- Conta Azure com permissão **Owner** (ou Contributor) na assinatura.
- **Cota de vCPU** nas regiões `Brazil South` e `East US` (4 VMs de 2 vCPUs).
- Cliente de **RDP** (nativo no Windows) e acesso ao **Azure Cloud Shell**.
- Provedores `Microsoft.Network`, `Microsoft.Compute` e `Microsoft.Storage` registrados.
- 💡 Configure **alerta de orçamento** antes de começar.

---

## 7. Passo a passo detalhado com evidências

### Bloco 1 — Redes virtuais e sub-redes

**Objetivo:** criar as 3 VNets, em 2 regiões, com faixas que não se sobrepõem.

**Portal:** `Virtual networks` → **Create**. Para cada VNet: Resource Group `rg-az104-mod04`, nome, região, espaço de endereços e sub-redes. Use a tag `Empresa : Slytech`.

📸 **Evidência — lista das 3 VNets e regiões** (`vnet-dev` e `vnet-hub` em Brazil South, `vnet-hml` em East US):

![Lista das VNets no Resource Group](evidencias/01-vnets-e-subnets-rg-az104-mod04.png)

📸 **Evidência — sub-redes, faixas, service endpoints e route tables (via PowerShell):**

![VNets e sub-redes via PowerShell](evidencias/13-powershell-vnets-subnets.png)

💡 O hub tem **3 sub-redes**: `snet-brazilsouth-2` (onde fica a NVA), `sub-hub01` e `sub-pvtendp` (reservada ao Private Endpoint, `10.1.2.0/24`).

---

### Bloco 2 — Máquinas virtuais

**Objetivo:** criar 4 VMs Windows Server 2025 para servir de NVA, origem de testes e destinos.

**Portal:** `Virtual machines` → **Create** → imagem **Windows Server 2025 Datacenter: Azure Edition**, tamanho `Standard_D2als_v7`, na VNet e sub-rede indicadas na [seção 5.2](#52-máquinas-virtuais). A `srv-nva` ficou no **hub**; `srv-dev01` no **dev**; `vm-win01` e `vm-win02` no **hml**.

📸 **Evidência — VMs (região, tamanho e imagem), registro A do DNS privado e storage** (seção final do script de auditoria):

![VMs, DNS e storage via PowerShell](evidencias/16-powershell-vms-dns-storage.png)

📸 **Evidência — rede da `srv-nva`** (NIC `srv-nva93`, sub-rede `vnet-hub / snet-brazilsouth-2`, IP privado `10.1.0.4`, **Accelerated networking: Enabled**, NSG `srv-nva93-nsg`, regra `AllowAnyRDPInbound` na porta 3389):

![Configuração de rede da srv-nva](evidencias/04-nva-route-tables-spokes.png)

**IP dinâmico vs. estático:** a NIC `vm-win0157` (`10.0.1.4`) ficou com IP privado **Static**; as demais, **Dynamic**. IP **estático** não muda e é ideal para destinos de rota, regras de firewall e DNS.

⚠️ **Segurança:** a regra `AllowAnyRDPInbound` libera RDP para **qualquer origem** (aceitável apenas em laboratório). Em produção, use **Azure Bastion**, **Just-in-Time** ou restrinja a origem.

---

### Bloco 3 — VNet Peering (regional e global)

**Objetivo:** conectar o hub a cada spoke, **nos dois sentidos**.

**Portal:** VNet → **Peerings** → **Add**. Foram criados 4 peerings:

| De | Nome | Estado | Acesso à VNet | Forwarded traffic |
|----|------|--------|---------------|-------------------|
| `vnet-hml` | `vnethml-to-vnethub` | Connected | True | **True** |
| `vnet-dev` | `vnetdev01-to-vnethub` | Connected | True | **True** |
| `vnet-hub` | `vnethub-to-vnetlocal` | Connected | True | False |
| `vnet-hub` | `vnethub-to-vnethml` | Connected | True | False |

- `vnet-dev ↔ vnet-hub` é **regional**; `vnet-hml ↔ vnet-hub` é **global**.
- 💡 **Por que `Allow forwarded traffic = True` nos spokes?** Para que cada spoke **aceite tráfego que a NVA encaminha** (que não nasceu no hub). Sem isso, o tráfego via NVA seria descartado.
- ⚠️ Os nomes dos peerings do hub (`...-to-vnetlocal`) ficaram pouco descritivos. Em projetos reais, padronize (`<origem>-to-<destino>`).

📸 **Evidência — peerings pelo portal** (as 3 VNets, status `Connected` e `Fully Synchronized`):

![Peerings no portal](evidencias/02-peerings-status-connected.png)

📸 **Evidência — peerings via PowerShell:**

![Peerings via PowerShell](evidencias/14-powershell-peerings.png)

---

### Bloco 4 — Rotas personalizadas (UDR) e NVA

**Problema:** o peering **não é transitivo**, então `srv-dev01` (dev) não alcança `vm-win01` (hml) apenas pelo hub.
**Solução:** rotas definidas pelo usuário mandando o tráfego **para a NVA** (`10.1.0.4`), que o repassa.

#### Etapa 4.1 — IP forwarding na NIC da NVA
**Portal:** NIC `srv-nva93` → **IP configurations** → marcar **Enable IP forwarding**. Sem isso, o Azure descarta pacotes que a NIC não originou.

#### Etapa 4.2 — Route tables
| Route table | Rota | Destino | Next hop | Associada a |
|-------------|------|---------|----------|-------------|
| `rt-dev` | `route-venthml` | `10.0.0.0/16` (hml) | `VirtualAppliance` `10.1.0.4` | `sub-dev01`, `snet-brazilsouth-2` (dev) |
| `rt-hml` | `route-vnet` | `10.2.0.0/16` (dev) | `VirtualAppliance` `10.1.0.4` | `sub-hml01`, `sub-hml02` |

📸 **Evidência — rotas, sub-redes associadas e NICs (com IP forwarding e alocação do IP):**

![Rotas, associações e NICs via PowerShell](evidencias/15-powershell-rotas-e-nics.png)

Na tabela de NICs, **só a `srv-nva93` está com `EnableIPForwarding = True`**.

#### Etapa 4.3 — Validar as rotas efetivas
**Portal:** NIC `srv-dev01406` → **Help → Effective routes**. Aparece a rota **`User`** `10.0.0.0/16` → `Virtual appliance` `10.1.0.4` (origem `route-venthml`), além das rotas padrão (`Default`), incluindo uma rota `/32` do tipo `InterfaceEndpoint` para o Private Endpoint (`10.1.2.4`).

📸 **Evidência:**

![Rotas efetivas da NIC srv-dev01406](evidencias/03-rotas-efetivas-e-conectividade.png)

#### Etapa 4.4 — Habilitar o encaminhamento dentro do Windows (referência)
A NVA também precisa **encaminhar pacotes no sistema operacional**. Comandos de referência (padrão do laboratório oficial da Microsoft; confirme o que foi usado no seu ambiente):

```powershell
# Na srv-nva (PowerShell como administrador)
Install-WindowsFeature RemoteAccess -IncludeManagementTools
Install-WindowsFeature -Name Routing -IncludeManagementTools -IncludeAllSubFeature
Install-WindowsFeature -Name "RSAT-RemoteAccess-Powershell"
Install-RemoteAccess -VpnType RoutingOnly
Get-NetAdapter | Set-NetIPInterface -Forwarding Enabled
```

E, para permitir o `tracert` (ICMP), nas VMs de destino:

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4-In" -Protocol ICMPv4
```

#### Etapa 4.5 — Testar a conectividade a partir da NVA
Dentro da `srv-nva` (acessada por RDP), `tracert` e `Test-NetConnection` na porta 3389:

| Destino | Saltos | Latência |
|---------|--------|----------|
| `10.2.0.4` (srv-dev01) | 1 | ~1 a 6 ms |
| `10.0.1.4` (vm-win01) | 1 | ~118 a 120 ms |
| `10.0.2.4` (vm-win02) | 1 | ~114 a 120 ms |

Os três retornam `TcpTestSucceeded: True` na porta 3389. Como o hub alcança **diretamente** os spokes pelo peering, o tracert mostra **1 salto**.

📸 **Evidência:**

![tracert a partir da NVA](evidencias/05-tracert-via-nva-spokes.png)

#### Etapa 4.6 — A prova da rota: tracert a partir da `srv-dev01`
O teste que comprova que o tráfego **passa pela NVA** é feito **a partir do spoke**. Na `srv-dev01` (`10.2.0.4`):

```powershell
foreach ($ip in "10.0.1.4","10.0.2.4") {
    Write-Host "=== TRACERT $ip (1o salto deve ser 10.1.0.4 = NVA) ===" -ForegroundColor Yellow
    tracert -d -h 8 $ip
    Write-Host "=== TCP 3389 $ip ===" -ForegroundColor Yellow
    Test-NetConnection -ComputerName $ip -Port 3389 -InformationLevel Quiet
}
```

**Resultado:**

| Destino | Salto 1 | Salto 2 |
|---------|---------|---------|
| `10.0.1.4` (vm-win01) | **`10.1.0.4`** (NVA) ~4 a 5 ms | `10.0.1.4` ~116 a 121 ms |
| `10.0.2.4` (vm-win02) | **`10.1.0.4`** (NVA) ~4 a 6 ms | `10.0.2.4` ~121 a 135 ms |

O **primeiro salto é a NVA** (`10.1.0.4`) e, só depois, o destino em East US. As duas conexões TCP 3389 retornam `True`. O `*` em uma das sondas é um pacote ICMP que expirou, o que é normal.

📸 **Evidência:**

![tracert da srv-dev01 passando pela NVA](evidencias/05b-tracert-srv-dev01-via-nva.png)

---

### Bloco 5 — Service Endpoint para o Storage

**Objetivo:** liberar o acesso ao storage **somente a partir de sub-redes específicas**.

#### Etapa 5.1 — Habilitar o Service Endpoint nas sub-redes
**Portal:** `vnet-dev` → **Service endpoints** → **Add** → serviço `Microsoft.Storage` → sub-redes `snet-brazilsouth-2` e `sub-dev01`. O estado fica **Succeeded**.

Na `vnet-hml`, a sub-rede `sub-hml01` recebeu `Microsoft.Storage.Global`, porque o storage está em **outra região** (Brazil South).

📸 **Evidência — service endpoints da `vnet-dev`:**

![Service endpoints na vnet-dev](evidencias/06-storage-service-endpoint-subnet.png)

#### Etapa 5.2 — Restringir o firewall do Storage e desabilitar o acesso público
**Portal:** `storage104mod` → **Security + networking → Networking** → liberar as redes virtuais (`vnet-dev / snet-brazilsouth-2` e `vnet-hml / sub-hml01`, ambas **Enabled**) e, em seguida, **Public network access: Disabled**.

📸 **Evidência — o aviso *"Virtual networks and IP address(es) settings are not in effect. Public network access is disabled."*:**

![Networking do storage com acesso público desabilitado](evidencias/07-storage-networking-service-endpoint.png)

💡 **Ponto-chave:** com o acesso público **desabilitado**, as regras de rede virtual (service endpoint) **deixam de valer**. O storage passa a ser acessível **somente por Private Endpoint** (Bloco 6).

---

### Bloco 6 — Private Endpoint e Private DNS

#### Etapa 6.1 — Criar o Private Endpoint
**Portal:** `storage104mod` → **Security + networking → Networking → Private endpoints** → **Create private endpoint** → nome `pvt-storage-files`, sub-recurso **file**, VNet `vnet-hub`, sub-rede `sub-pvtendp`, integração com **Private DNS zone** `privatelink.file.core.windows.net`.

Resultado: conexão **Approved** (*Auto-Approved*) e NIC `pvt-storage-files-nic` com IP privado **`10.1.2.4`**.

📸 **Evidência:**

![Private Endpoint do storage](evidencias/08-storage104mod-private-endpoint.png)

#### Etapa 6.2 — Conferir o desenho no Resource Visualizer
**Portal:** `rg-az104-mod04` → **Resource visualizer**, que desenha as dependências entre VMs, NICs, NSGs, VNets, Private Endpoint, zonas DNS e storage.

📸 **Evidência:**

![Resource Visualizer do Resource Group](evidencias/09-resource-visualizer-e-file-share.png)

#### Etapa 6.3 — Conferir o file share
**Portal:** `storage104mod` → **Data storage → File shares → `az104`**. O share é um *SMB Classic file share*, com URL `https://storage104mod.file.core.windows.net/az104`, 1024 GiB provisionados (1205 IOPS, burst 5000, 81 MiB/s), *soft delete* de 7 dias e **StandardV2_LRS**.

📸 **Evidência:**

![Share az104](evidencias/09b-storage-file-share.png)

⚠️ **Custo:** nesse modelo, o valor segue a capacidade **provisionada**, não a usada. Confira no Cost Management e apague ao final.

#### Etapa 6.4 — Vincular a zona privada às 3 VNets
**Portal:** `privatelink.file.core.windows.net` → **Virtual Network Links**:

| VNet | Status | Auto-registration | Fallback to Internet |
|------|--------|-------------------|----------------------|
| `vnet-hub` | Completed | Disabled | Disabled |
| `vnet-dev` | Completed | Disabled | Disabled |
| `vnet-hml` | Completed | Disabled | Disabled |

💡 `Auto-registration` fica **desabilitado** nas zonas `privatelink`: os registros são criados pelo **Private Endpoint**, não pelas VMs. O registro `A storage104mod` → `10.1.2.4` (TTL 10) aparece no print `16`.

📸 **Evidência:**

![Links da zona privatelink](evidencias/10-private-dns-zone-e-vnet-links.png)

#### Etapa 6.5 — Testar DNS e SMB a partir da `srv-dev01`
```powershell
hostname
Resolve-DnsName storage104mod.file.core.windows.net
Test-NetConnection storage104mod.file.core.windows.net -Port 445
Get-SmbMapping
```

**Resultado:**
- **DNS:** `CNAME` (TTL 60) para `storage104mod.privatelink.file.core.windows.net` e registro **`A` `10.1.2.4`** (TTL 10).
- **SMB:** `RemoteAddress: 10.1.2.4`, `SourceAddress: 10.2.0.4`, **`TcpTestSucceeded: True`** na porta 445.
- **Unidade mapeada:** `Z:` → `\\storage104mod.file.core.windows.net\az104`, `Status: OK`.

📸 **Evidência — DNS e unidade mapeada no Explorador de Arquivos:**

![Resolução DNS e unidade Z: mapeada](evidencias/11-teste-dns-e-unidade-mapeada.png)

📸 **Evidência — teste SMB, `Get-SmbMapping` e arquivos no share** (o arquivo `teste-privatelink.txt` foi criado pela VM; o horário aparece em UTC, por isso difere do horário de Brasília):

![Teste SMB e conteúdo do share](evidencias/11b-smb-e-unidade-mapeada.png)

**Como a unidade foi mapeada:** no portal, `az104` → **Connect** → Windows, que gera um script com `cmdkey` e `New-PSDrive -Persist`.

⚠️ **Esse script contém a chave da conta de armazenamento em texto.** **Nunca** o publique no GitHub nem em prints.

---

### Bloco 7 — Limpeza (FinOps)

**Objetivo:** remover tudo para não gerar custo.

**Portal:** `rg-az104-mod04` → **Delete resource group**. A janela lista os **39 recursos** que serão removidos (incluindo tipos ocultos) e exige digitar o **nome do RG** para confirmar.

📸 **Evidência — janela de confirmação:**

![Janela de exclusão do Resource Group](evidencias/12-paragem-ou-remocao-recursos.png)

📸 **Evidência — exclusão em andamento** (*Deleting resource group rg-az104-mod04 — Running*):

![Notificação de exclusão em andamento](evidencias/12b-paragem-ou-remocao-recursos.png)

✅ **Ambiente removido (custo zero).** Antes de excluir, foram tirados os prints de todas as evidências, porque eles dependem dos recursos ativos.

---

## 8. Resultados dos testes

| Teste | Esperado | Obtido | Evidência |
|-------|----------|--------|-----------|
| VNets sem sobreposição | 3 faixas distintas | ✅ `10.0/1/2.0.0/16` | `01`, `13` |
| Peerings hub ↔ spokes | 4 peerings `Connected` | ✅ 4/4 | `02`, `14` |
| Forwarded traffic nos spokes | `True` nos spokes | ✅ | `14` |
| IP forwarding só na NVA | `True` na `srv-nva93` | ✅ | `04`, `15` |
| Rotas apontando para a NVA | `rt-dev` e `rt-hml` → `10.1.0.4` | ✅ | `03`, `15` |
| Tráfego dev → hml passa pela NVA | 1º salto `10.1.0.4` | ✅ | `05b` |
| Hub alcança os spokes | `True` na porta 3389 | ✅ | `05` |
| Service Endpoint | `Succeeded` | ✅ | `06`, `07` |
| Acesso público do storage | `Disabled` | ✅ | `07`, `16` |
| Private Endpoint | `Approved`, IP `10.1.2.4` | ✅ | `08` |
| DNS privado | CNAME → privatelink → `10.1.2.4` | ✅ | `11` |
| SMB pelo endpoint privado | Porta 445 `True`; unidade `Z:` | ✅ | `11`, `11b` |
| Limpeza | RG removido | ✅ | `12`, `12b` |

---

## 9. Comandos PowerShell utilizados

### 9.1 Auditoria no Azure Cloud Shell

```powershell
$rg = "rg-az104-mod04"

"=== 1. VNETS E SUBNETS ==="
Get-AzVirtualNetwork -ResourceGroupName $rg | ForEach-Object {
  $v = $_
  $v.Subnets | Select-Object @{N="VNet";E={$v.Name}}, @{N="Regiao";E={$v.Location}},
    @{N="EspacoVNet";E={$v.AddressSpace.AddressPrefixes -join ","}},
    @{N="Subnet";E={$_.Name}}, @{N="Prefixo";E={$_.AddressPrefix -join ","}},
    @{N="ServiceEndpoints";E={$_.ServiceEndpoints.Service -join ","}},
    @{N="RouteTable";E={ if ($_.RouteTable) { ($_.RouteTable.Id -split "/")[-1] } }}
} | Format-Table -AutoSize

"=== 2. PEERINGS ==="
Get-AzVirtualNetwork -ResourceGroupName $rg | ForEach-Object {
  $n = $_.Name
  Get-AzVirtualNetworkPeering -ResourceGroupName $rg -VirtualNetworkName $n |
    Select-Object @{N="De";E={$n}}, Name, PeeringState, AllowVirtualNetworkAccess, AllowForwardedTraffic
} | Format-Table -AutoSize

"=== 3. ROTAS (UDR) E SUBNETS ASSOCIADAS ==="
Get-AzRouteTable -ResourceGroupName $rg | ForEach-Object {
  $rt = $_.Name
  $_.Routes | Select-Object @{N="RouteTable";E={$rt}}, Name, AddressPrefix, NextHopType, NextHopIpAddress
} | Format-Table -AutoSize
Get-AzRouteTable -ResourceGroupName $rg | Select-Object Name,
  @{N="Subnets";E={($_.Subnets.Id | ForEach-Object { (($_ -split "/")[8]) + "/" + (($_ -split "/")[-1]) }) -join "; "}} | Format-Table -AutoSize

"=== 4. NICs: IP, ALOCACAO E IP FORWARDING ==="
Get-AzNetworkInterface -ResourceGroupName $rg | Select-Object Name, EnableIPForwarding,
  @{N="IPPrivado";E={$_.IpConfigurations[0].PrivateIpAddress}},
  @{N="Alocacao";E={$_.IpConfigurations[0].PrivateIpAllocationMethod}},
  @{N="Subnet";E={($_.IpConfigurations[0].Subnet.Id -split "/")[-1]}} | Format-Table -AutoSize

"=== 5. VMs ==="
Get-AzVM -ResourceGroupName $rg | Select-Object Name, Location,
  @{N="Tamanho";E={$_.HardwareProfile.VmSize}},
  @{N="Imagem";E={$_.StorageProfile.ImageReference.Sku}} | Format-Table -AutoSize

"=== 6. DNS PRIVADO E STORAGE ==="
Get-AzPrivateDnsRecordSet -ResourceGroupName $rg -ZoneName "privatelink.file.core.windows.net" |
  Select-Object Name, RecordType, Ttl, @{N="Valor";E={($_.Records | ForEach-Object { $_.Ipv4Address }) -join ","}} | Format-Table -AutoSize
Get-AzStorageAccount -ResourceGroupName $rg -Name storage104mod |
  Select-Object StorageAccountName, Location, Kind, @{N="SKU";E={$_.Sku.Name}}, PublicNetworkAccess | Format-List
```

### 9.2 Testes dentro da `srv-nva` (RDP)

```powershell
foreach ($ip in "10.2.0.4","10.0.1.4","10.0.2.4") {
    Write-Host "=== TRACERT $ip ===" -ForegroundColor Yellow
    tracert -d -h 8 $ip
    Write-Host "=== TCP 3389 $ip ===" -ForegroundColor Yellow
    Test-NetConnection -ComputerName $ip -Port 3389 -InformationLevel Quiet
}
```

### 9.3 Testes dentro da `srv-dev01` (RDP)

```powershell
# Rota via NVA
foreach ($ip in "10.0.1.4","10.0.2.4") {
    tracert -d -h 8 $ip
    Test-NetConnection -ComputerName $ip -Port 3389 -InformationLevel Quiet
}

# DNS privado e SMB
Resolve-DnsName storage104mod.file.core.windows.net
Test-NetConnection storage104mod.file.core.windows.net -Port 445
Get-SmbMapping
"Teste AZ-104 Mod04 - $(Get-Date)" | Out-File Z:\teste-privatelink.txt
dir Z:\
```

### 9.4 Equivalentes em Azure CLI (referência)

```bash
RG=rg-az104-mod04

# Peerings (nos dois sentidos) — Allow forwarded traffic nos spokes
az network vnet peering create -g $RG -n vnetdev01-to-vnethub --vnet-name vnet-dev --remote-vnet vnet-hub --allow-vnet-access --allow-forwarded-traffic
az network vnet peering create -g $RG -n vnethub-to-vnetlocal --vnet-name vnet-hub --remote-vnet vnet-dev --allow-vnet-access
az network vnet peering create -g $RG -n vnethml-to-vnethub   --vnet-name vnet-hml --remote-vnet vnet-hub --allow-vnet-access --allow-forwarded-traffic
az network vnet peering create -g $RG -n vnethub-to-vnethml   --vnet-name vnet-hub --remote-vnet vnet-hml --allow-vnet-access

# IP forwarding na NIC da NVA
az network nic update -g $RG -n srv-nva93 --ip-forwarding true

# Rotas
az network route-table create -g $RG -n rt-dev -l brazilsouth
az network route-table route create -g $RG --route-table-name rt-dev -n route-venthml \
  --address-prefix 10.0.0.0/16 --next-hop-type VirtualAppliance --next-hop-ip-address 10.1.0.4
az network route-table create -g $RG -n rt-hml -l eastus
az network route-table route create -g $RG --route-table-name rt-hml -n route-vnet \
  --address-prefix 10.2.0.0/16 --next-hop-type VirtualAppliance --next-hop-ip-address 10.1.0.4
az network vnet subnet update -g $RG --vnet-name vnet-dev -n sub-dev01 --route-table rt-dev
az network vnet subnet update -g $RG --vnet-name vnet-dev -n snet-brazilsouth-2 --route-table rt-dev
az network vnet subnet update -g $RG --vnet-name vnet-hml -n sub-hml01 --route-table rt-hml
az network vnet subnet update -g $RG --vnet-name vnet-hml -n sub-hml02 --route-table rt-hml

# Service endpoints
az network vnet subnet update -g $RG --vnet-name vnet-dev -n snet-brazilsouth-2 --service-endpoints Microsoft.Storage
az network vnet subnet update -g $RG --vnet-name vnet-dev -n sub-dev01 --service-endpoints Microsoft.Storage
az network vnet subnet update -g $RG --vnet-name vnet-hml -n sub-hml01 --service-endpoints Microsoft.Storage.Global

# Limpeza
az group delete -n $RG --yes --no-wait
```

---

## 10. Erros comuns e como resolver

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Tráfego dev → hml não passa pela NVA | Falta rota, ou rota não associada à sub-rede | Confira **Effective routes** da NIC e a associação da route table |
| Tráfego chega à NVA e **não segue** | IP forwarding desabilitado na NIC **ou** no Windows | Habilite na NIC e rode `Set-NetIPInterface -Forwarding Enabled` |
| Tráfego é descartado no spoke | `Allow forwarded traffic` desabilitado no peering do spoke | Habilite no peering do spoke para o hub |
| `tracert` sem resposta | Firewall do Windows bloqueando ICMP | Crie a regra `Allow ICMPv4-In` |
| Não consigo criar o peering | Faixas de IP sobrepostas | Redesenhe os CIDRs |
| Peering `Initiated`, não `Connected` | Falta o sentido oposto | Crie o peering na outra VNet |
| `storage104mod...` resolve para IP público | Zona `privatelink` não vinculada à VNet da VM | Adicione o *Virtual Network Link* da VNet |
| Porta 445 falha | Sem rota/DNS para o endpoint, ou provedor bloqueando a 445 | Confira o DNS (`10.1.2.4`) e se a origem está nas VNets ligadas |
| Portal não lista o conteúdo do share | Acesso público desabilitado | Esperado: use uma VM com acesso ao Private Endpoint |
| Erro `ScopeLocked` ao excluir | Lock aplicado no RG | Remova o lock antes de excluir |
| Cobrança após o laboratório | Recursos esquecidos | Apague o RG e confira o **Cost Management** |

---

## 11. Lições aprendidas (foco no AZ-104)

1. **Peering não é transitivo.** Para dois spokes conversarem via hub é preciso **UDR + NVA/Firewall** no hub.
2. **A NVA exige 3 coisas:** IP forwarding na **NIC**, encaminhamento no **sistema operacional** e **`Allow forwarded traffic`** nos peerings dos spokes.
3. **`VirtualAppliance` é o tipo de next hop** usado para apontar para uma NVA, informando o seu IP.
4. **Effective routes** é a ferramenta para saber qual rota está valendo de fato.
5. **`tracert` prova o caminho.** O primeiro salto `10.1.0.4` comprova que o tráfego passou pela NVA.
6. **Peering regional × global:** mesma região × regiões diferentes (o global é cobrado por tráfego).
7. **Service Endpoint × Private Endpoint:** o primeiro mantém o IP público do serviço (com firewall por sub-rede); o segundo cria um **IP privado** na VNet e permite **desabilitar o acesso público**.
8. **Com *Public network access: Disabled*, as regras de VNet do storage deixam de valer.** Só o Private Endpoint funciona.
9. **`Microsoft.Storage.Global`** permite o service endpoint para storage em **outra região**.
10. **Private DNS Zone `privatelink.file.core.windows.net`** deve ser **vinculada a todas as VNets** que vão resolver o nome. O nome público vira um **CNAME** para o `privatelink`.
11. **Auto-registration** é para VMs; em zonas `privatelink` o registro vem do **Private Endpoint**.
12. **IP estático** para destinos de rota/firewall/DNS; IP dinâmico fica atrelado à NIC.
13. **Nomes de sub-rede** só precisam ser únicos dentro da VNet.
14. **FinOps:** 4 VMs, IPs públicos, peering global e file share provisionado cobram mesmo sem uso. **Apague o RG ao final.**
15. **Segurança:** RDP aberto para `Any` e a chave do storage em scripts são riscos. Use Bastion/JIT e nunca publique credenciais.

---

## 12. Próximos passos

- [ ] **Azure Bastion** no hub, para remover IPs públicos e RDP aberto.
- [ ] **Azure Firewall** no lugar da NVA Windows, para roteamento transitivo gerenciado e com regras.
- [ ] **Network Watcher** (*Next hop*, *Connection troubleshoot*, *IP flow verify*) para diagnosticar rotas sem entrar nas VMs.
- [ ] **NSG com ASG** para restringir RDP/SMB por função.
- [ ] **Private Endpoint para outros serviços** (Blob, Key Vault) com suas zonas `privatelink`.
- [ ] **Infraestrutura como Código:** reconstruir o laboratório com **Bicep** e **Terraform**.

---

## 13. Glossário

| Termo | Significado |
|-------|-------------|
| **VNet / Sub-rede** | Rede virtual privada e sua subdivisão. |
| **CIDR** | Notação de faixa de IP (ex.: `10.1.0.0/16`). |
| **Hub-and-Spoke** | Topologia com centro (hub) e raios (spokes). |
| **VNet Peering** | Ligação privada entre duas VNets. |
| **Allow forwarded traffic** | Aceita tráfego que não nasceu na VNet remota (ex.: encaminhado por NVA). |
| **UDR / Route Table** | Rotas definidas pelo usuário que sobrescrevem as padrão. |
| **Next hop** | Próximo salto do pacote. |
| **NVA** | Network Virtual Appliance (roteador/firewall em VM). |
| **IP forwarding** | Permite que uma NIC/SO encaminhe pacotes que não são dele. |
| **Effective routes** | Rotas que realmente valem para uma NIC. |
| **Service Endpoint** | Estende a identidade da sub-rede ao serviço (ex.: Storage). |
| **Private Endpoint** | NIC com IP privado ligada a um recurso específico. |
| **Private DNS Zone** | Zona DNS que resolve nomes só nas VNets vinculadas. |
| **privatelink** | Sufixo da zona que resolve o endpoint privado de um serviço. |
| **CNAME** | Registro DNS que aponta um nome para outro. |
| **Azure Files / SMB** | Compartilhamento de arquivos na nuvem / protocolo (porta 445). |
| **UTC** | Horário universal; a VM exibe datas 3 horas à frente de Brasília. |
| **FinOps** | Controle e otimização de custos na nuvem. |

---

## 14. Estrutura do repositório

```text
az104-intersite-connectivity/
├── README.md
└── evidencias/
    ├── 01-vnets-e-subnets-rg-az104-mod04.png
    ├── 02-peerings-status-connected.png
    ├── 03-rotas-efetivas-e-conectividade.png
    ├── 04-nva-route-tables-spokes.png
    ├── 05-tracert-via-nva-spokes.png
    ├── 05b-tracert-srv-dev01-via-nva.png
    ├── 06-storage-service-endpoint-subnet.png
    ├── 07-storage-networking-service-endpoint.png
    ├── 08-storage104mod-private-endpoint.png
    ├── 09-resource-visualizer-e-file-share.png
    ├── 09b-storage-file-share.png
    ├── 10-private-dns-zone-e-vnet-links.png
    ├── 11-teste-dns-e-unidade-mapeada.png
    ├── 11b-smb-e-unidade-mapeada.png
    ├── 12-paragem-ou-remocao-recursos.png
    ├── 12b-paragem-ou-remocao-recursos.png
    ├── 13-powershell-vnets-subnets.png
    ├── 14-powershell-peerings.png
    ├── 15-powershell-rotas-e-nics.png
    └── 16-powershell-vms-dns-storage.png
```

---

*Documentação elaborada por **Erlan Fernando ([@FerTerminador17](https://github.com/FerTerminador17))** durante os estudos para a certificação **Microsoft Certified: Azure Administrator Associate (AZ-104)**. Laboratório executado em dezembro/2026; todos os recursos foram excluídos ao final.*
