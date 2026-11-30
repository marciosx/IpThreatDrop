# 🛡️ IpThreatDrop - Blocklist Unificada

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/version-4.0.3-green.svg" alt="Versão">
  <img src="https://img.shields.io/github/last-commit/marciosx/IpThreatDrop" alt="Última atualização">
  <img src="https://img.shields.io/badge/fontes-91-blue.svg" alt="Fontes">
  <img src="https://img.shields.io/badge/allowlist-diária-green.svg" alt="Allowlist">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?color=orange&label=IPs&query=%24.ips_unicos&url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarciosx%2FIpThreatDrop%2Fmain%2Fstats.json" alt="IPs únicos">
  <img src="https://img.shields.io/badge/dynamic/json?color=blue&label=Size&query=%24.tamanho_kb&url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarciosx%2FIpThreatDrop%2Fmain%2Fstats.json&suffix=KB" alt="Tamanho">
  <img src="https://img.shields.io/badge/blocklist-até%20300k%20linhas-orange.svg" alt="Blocklist">
</p>

## 📋 Descrição

**IpThreatDrop** é a **Blocklist Unificada** — uma lista de IPs e blocos CIDR maliciosos atualizada automaticamente a partir de **dezenas de fontes** de threat intelligence (Spamhaus DROP, abuse.ch, SERPRO, ThreatFox, CrowdSec, AbuseIPDB, BlackShield, NETSHIELD, IpInsights, StopForumSpam, CINS, DShield, IPsum, Phishing.Database, AlienVault OTX, entre outras).

Os dados são gerados pela **aplicação IpThreatDrop v4.0.3** (painel web próprio, executado em Docker ou instalação nativa em Linux), que faz:

- 🔒 Coleta de **91 fontes ativas** (listas públicas, APIs e pulses OTX), cada uma com seu próprio intervalo de atualização
- 🛡️ Aplica uma **allowlist automática** de serviços conhecidos (nuvem, CDN, DNS públicos, bancos, colaboração), atualizada diariamente
- 🧹 **Limpeza e deduplicação** com descarte de entradas inválidas e detecção de fontes redundantes
- ⚖️ **Pesos por fonte com autoajuste** conforme a qualidade observada de cada fonte
- 📊 **Score e nível de risco** (alto / médio / baixo) por concordância entre fontes
- 🚀 Publicação no GitHub de `IpThreatDrop.txt`, `allowlist.txt`, `resumo.txt`, `stats.json` e `historico.csv` em um único commit
- 📣 Aviso no **Telegram** a cada publicação, com entradas novas/removidas e alertas de fontes

---

## 🔒 O Que é a Allowlist?

A allowlist é um conjunto de IPs e CIDRs que **nunca serão bloqueados**, mesmo que apareçam nas fontes de threat intelligence. Isso garante que serviços essenciais continuem funcionando sem interrupção.

### ✅ Serviços na Allowlist

As faixas são obtidas direto das listas oficiais de cada provedor e atualizadas **uma vez por dia (00:00)** ou manualmente pelo painel.

| Empresa / Serviço | Serviços | Importância |
|-------------------|----------|-------------|
| **Google** | GCP, Workspace | Nuvem, e-mail, pesquisas |
| **Amazon AWS** | EC2, S3, CloudFront | Hospedagem em nuvem |
| **Microsoft** | Azure, Microsoft 365, Teams | Serviços corporativos |
| **Cloudflare** | CDN, DNS, DDoS Protection | Proteção de sites |
| **Oracle Cloud** | OCI | Nuvem |
| **Fastly / Akamai** | CDN, WAF | Distribuição de conteúdo |
| **GitHub** | Pages, API, Actions, Git | DevOps |
| **Zoom / Telegram** | Reuniões, mensagens | Comunicação |
| **Fortinet** | Serviços FortiGuard | Segurança |
| **Bancos brasileiros** | Internet banking, APIs | Serviços financeiros |
| **Monitoramento** | Datadog, Pingdom, UptimeRobot | Observabilidade e uptime |
| **Antivírus** | Bitdefender, ESET, Kaspersky, etc. | Endpoint Protection |
| **DNS Públicos** | Google, Cloudflare, OpenDNS, Level3, etc. | Resolução DNS pública |

> **Exceção por abuso:** um IP com mais de 5.000 denúncias no AbuseIPDB continua bloqueado como IP único, mesmo estando dentro de uma faixa da allowlist (ex.: uma VM comprometida em nuvem pública).

### 🎯 Exemplo Prático

**Cenário 1:** O IP `8.8.8.8` (Google DNS) aparece em uma lista de IPs maliciosos.

- ❌ **Sem allowlist:** o IP seria bloqueado, e você perderia acesso ao DNS do Google
- ✅ **Com allowlist:** o IP é removido automaticamente da blocklist, mantendo seu DNS funcionando

**Cenário 2:** O IP `34.98.103.74` (Google Cloud, hospedando um serviço legítimo) aparece em uma blocklist.

- ❌ **Sem allowlist:** o IP seria bloqueado
- ✅ **Com allowlist:** o IP é removido porque a faixa `34.98.64.0/18` (Google Cloud) está coberta
- ⚠️ **Exceção:** se esse IP tivesse mais de 5.000 denúncias no AbuseIPDB, ele seria mantido na blocklist

### 🛡️ Como Funciona

1. **Coleta** — cada fonte é baixada no seu próprio intervalo (30 min a 48 h). Se uma fonte não muda entre duas coletas, o intervalo dela aumenta automaticamente
2. **Interpretação** — o formato de cada fonte é reconhecido (txt, csv, json, API); fontes que publicam faixas viram CIDR, fontes que publicam IPs entram como IP único
3. **Limpeza** — entradas inválidas, duplicadas e faixas grandes demais (anti-envenenamento) são descartadas; fontes que são cópia quase total de outra são identificadas
4. **Allowlist** — IPs/CIDRs dentro de faixas protegidas são removidos (com a exceção por abuso)
5. **Score** — cada entrada recebe um score pela soma dos pesos das fontes que a listaram; os pesos se autoajustam conforme a qualidade de cada fonte
6. **Níveis de risco** — as entradas são separadas em alto, médio e baixo
7. **Publicação** — a `IpThreatDrop.txt` reúne os IPs de maior risco, ordenados por score, até o limite de 300 mil linhas, e é enviada ao GitHub junto com os demais arquivos

---

## 📊 Fluxo de Processamento

```mermaid
graph TD
    A[91 Fontes de Threat Intelligence] --> B[Coleta com intervalo adaptativo]
    B --> D[Interpretação + validação]
    D --> E[Deduplicação + fontes redundantes]
    AL[Allowlist oficial - diária] --> F
    E --> F{IP em allowlist?}
    F -->|Sim, sem abuso| G[Descartado]
    F -->|Não, ou +5000 denúncias| H[Score com pesos autoajustáveis]
    H --> N[Níveis alto / médio / baixo]
    N --> I[IpThreatDrop.txt]
    AL --> J[allowlist.txt]
    I --> L[GitHub]
    J --> L
    L --> T[Aviso no Telegram]
```

## 📦 Principais Fontes

O IpThreatDrop usa **91 fontes ativas**. A lista completa, com a quantidade de entradas e o peso de cada fonte (original → ajustado), é publicada a cada execução no [`resumo.txt`](resumo.txt).

Fontes com maior contribuição na última execução:

| # | Fonte | Fornece |
|---|-------|---------|
| 1 | `Phishing.Database` | IPs ativos de phishing |
| 2 | `IpInsightsBlocklist` | Blocklist agregada de IPs maliciosos |
| 3 | `BlackShield` | IPs maliciosos (BlackShield Threat Intel) |
| 4 | `NETSHIELD` | Active IP Blacklist |
| 5 | `StopForumSpam` | IPs de spammers em fóruns |
| 6 | `Threat Intelligence Feeds (mini)` | Feed consolidado de IOCs |
| 7 | `Phishing Army` | Infraestrutura de phishing |
| 8 | `Spamhaus DROP` | Blocos CIDR de redes sequestradas e sob controle de criminosos |
| 9 | `abuse.ch` (ThreatFox, Feodo, SSLBL) | C2 e infraestrutura de malware |
| 10 | `AbuseIPDB` | IPs reportados por abuso (via API) |
| 11 | `AlienVault OTX` | IOCs de pulses selecionados (via API) |
| 12 | `SERPRO` | Blocklist oficial do SERPRO |

## 🚀 Como Usar

**Em firewalls (Fortigate/pfSense/OPNsense)**

```
URL: https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt
```

**Em MikroTik RouterOS**

O RouterOS não importa a lista em texto puro. Gere um `.rsc` no Linux e importe no roteador:

```bash
curl -fsSL https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt |
  grep -E '^[0-9]' | cut -d'#' -f1 |
  awk 'BEGIN{print "/ip firewall address-list remove [find list=IpThreatDrop]"; print "/ip firewall address-list"}
       NF{print "add list=IpThreatDrop address=" $1}' > IpThreatDrop.rsc
```

```
/import file-name=IpThreatDrop.rsc
/ip firewall raw add chain=prerouting src-address-list=IpThreatDrop action=drop comment="IpThreatDrop"
```

**Em iptables**

```bash
URL="https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt"

ipset create ipthreatdrop     hash:net maxelem 400000 -exist
ipset create ipthreatdrop-tmp hash:net maxelem 400000 -exist
ipset flush  ipthreatdrop-tmp

curl -fsSL "$URL" | grep -E '^[0-9]' | cut -d'#' -f1 |
  awk 'NF{print "add ipthreatdrop-tmp " $1 " -exist"}' | ipset restore

ipset swap    ipthreatdrop-tmp ipthreatdrop
ipset destroy ipthreatdrop-tmp

iptables -C INPUT -m set --match-set ipthreatdrop src -j DROP 2>/dev/null ||
  iptables -I INPUT -m set --match-set ipthreatdrop src -j DROP
```

**Em Python**

```python
import requests

url = "https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt"
response = requests.get(url, timeout=60)
response.raise_for_status()
ips = [line.split('#', 1)[0].strip() for line in response.text.splitlines()
       if line[:1].isdigit()]
```

**Em PowerShell**

```powershell
$url = "https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt"
$conteudo = (Invoke-WebRequest -Uri $url -UseBasicParsing -TimeoutSec 60).Content
$ips = $conteudo -split "`r?`n" |
    Where-Object { $_ -match '^[0-9]' } |
    ForEach-Object { ($_ -split '#')[0].Trim() }
```

### 🔄 Frequência de Atualização

Automática: a lista publicada no GitHub é atualizada **a cada 6 horas**.

- Cada fonte é coletada no próprio intervalo (30 min a 48 h, com ajuste automático)
- A allowlist é atualizada uma vez por dia, às 00:00

### 📝 Formato do Arquivo

```
<IP ou CIDR> # score=<N> <origem1,origem2,...>

# IPs individuais (não agregados)
66.132.172.5 # score=4.0 binarydefense
66.132.172.100 # score=5.0 threatfox
66.132.172.200 # score=7.5 serpro,blocklist.brute,cins

# Sub-redes agregadas com máscaras dinâmicas
66.132.186.0/24 # score=12.0 subnet-agregado(188_IPs) binarydefense,cins,threatfox,serpro
66.132.195.0/26 # score=8.0 subnet-agregado(45_IPs) opendbl-tor,serpro
66.132.200.0/30 # score=9.5 subnet-agregado(4_IPs) threatfox,cps-avanzato-c2
66.132.210.32/29 # score=10.0 subnet-agregado(6_IPs) OTX_HoneyAI_Network_Services_Attack_Feed,cps-avanzato-c2
```

### 🔧 Como os Dados São Coletados

Os dados são gerados automaticamente pela aplicação **IpThreatDrop v4.0.3**, que substituiu o antigo script PowerShell (Blocklist Unifier).

**Aplicação:** IpThreatDrop (painel web)

- 🔒 91 fontes ativas (listas públicas, APIs e pulses OTX)
- 🚀 Intervalo de coleta por fonte, com ajuste automático quando a fonte não muda
- 🧹 Deduplicação, descarte de inválidos e detecção de fontes redundantes
- ⚖️ Score de ameaça com pesos por fonte que se autoajustam
- 📊 Níveis de risco alto, médio e baixo
- 🛡️ Allowlist oficial atualizada diariamente, com exceção por abuso
- 🔍 Página de consulta: mostra se um IP está em alguma lista, o peso recebido e se está na allowlist ou dentro de algum CIDR
- 📣 Relatório de cada publicação no Telegram
- ☁️ Publicação no GitHub e envio WebDAV com verificação pós-envio

### 🛡️ Segurança do Processo

A aplicação implementa múltiplas camadas de proteção:

- ✅ **Validação de formato** de cada entrada (inválidos são descartados)
- ✅ **Anti-envenenamento de feed** (descarta faixas CIDR grandes demais)
- ✅ **Allowlist oficial** com exceção controlada por abuso (AbuseIPDB)
- ✅ **Filtro de redes de nuvem/CDN** para reduzir falsos positivos
- ✅ **Detecção de fontes redundantes** (cópias de outras fontes)
- ✅ **Autoajuste de pesos** conforme a qualidade de cada fonte
- ✅ **Controle de variação** (entradas novas, removidas e rotatividade a cada execução)
- ✅ **Verificação pós-envio** do arquivo publicado
- ✅ **Histórico** de execuções em `historico.csv`

### ⚠️ Aviso

Esta lista é fornecida **"como está"**, sem garantias de qualquer tipo. Recomenda-se:

- ✅ Testar antes de usar em produção
- ✅ Manter backups regulares
- ✅ Verificar periodicamente a precisão dos dados
- ✅ Monitorar falsos positivos
- ✅ Ter um plano de contingência

**O uso desta lista é de inteira responsabilidade do usuário.**

### 📜 Licença

MIT License

Copyright (c) 2026 marciosx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 📊 Estatísticas

Os números abaixo são atualizados automaticamente a cada execução:

| Métrica | Valor |
|---------|-------|
| Total de IPs/CIDRs únicos | [![IPs](https://img.shields.io/badge/dynamic/json?color=orange&label=IPs&query=%24.ips_unicos&url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarciosx%2FIpThreatDrop%2Fmain%2Fstats.json)](https://github.com/marciosx/IpThreatDrop/blob/main/stats.json) |
| Tamanho do arquivo | [![Size](https://img.shields.io/badge/dynamic/json?color=blue&label=Size&query=%24.tamanho_kb&url=https%3A%2F%2Fraw.githubusercontent.com%2Fmarciosx%2FIpThreatDrop%2Fmain%2Fstats.json&suffix=KB)](https://github.com/marciosx/IpThreatDrop/blob/main/stats.json) |
| Última atualização | [![Last commit](https://img.shields.io/github/last-commit/marciosx/IpThreatDrop)](https://github.com/marciosx/IpThreatDrop/commits/main) |

## 🐛 Bugs e Sugestões

Encontrou um problema ou tem uma sugestão?

- **Reportar bug:** [Abra uma issue](https://github.com/marciosx/IpThreatDrop/issues/new) com:
  - Descrição do problema
  - IP/fonte afetada (se aplicável)
  - Comando/output do erro
- **Sugerir nova fonte:** abra uma issue com o nome da fonte e URL
- **Contribuir:** [Pull requests](https://github.com/marciosx/IpThreatDrop/pulls) são bem-vindos

## 📧 Contato

- **Issues:** [GitHub Issues](https://github.com/marciosx/IpThreatDrop/issues)
- **Email:** marciosx@gmail.com

## 🎯 Download

### Allowlist (serviços críticos)

```bash
wget https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/allowlist.txt
curl -O https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/allowlist.txt
```

### Blocklist completa (última versão)

```bash
wget https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt
curl -O https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/IpThreatDrop.txt
```

### Resumo e Stats (última execução)

```bash
curl -s https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/resumo.txt
curl -s https://raw.githubusercontent.com/marciosx/IpThreatDrop/main/stats.json | jq
```