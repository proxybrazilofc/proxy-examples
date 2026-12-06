# Proxy Brazil — Exemplos de Integração (HTTP e SOCKS5)

Exemplos práticos e legítimos de integração com os **5 tipos de proxy** da [Proxy Brazil](https://proxybrazil.com):

| Tipo de Proxy | Protocolos | Característica principal |
| :--- | :--- | :--- |
| **Proxy Móvel 4G Dedicado BR** | HTTP / SOCKS5 | Rede móvel brasileira própria com rotação de IP |
| **Proxy ISP Dedicado** | HTTP / SOCKS5 | IP residencial fixo hospedado em datacenter |
| **Proxy Datacenter IPv4 Dedicado** | HTTP / SOCKS5 | Baixa latência e alta largura de banda |
| **Proxy IPv6 Premium BR** | HTTP / SOCKS5 | Blocos IPv6 brasileiros (requer registro DNS `AAAA` no destino) |
| **Proxy Residencial Rotativo** | HTTP / SOCKS5 | Cobertura em mais de 190 países com tráfego sob demanda |

### Links oficiais
- Site oficial: [proxybrazil.com](https://proxybrazil.com)
- Comparador dos 5 tipos de proxy: [proxybrazil.com/comparar-proxies](https://proxybrazil.com/comparar-proxies)
- Documentação de API: [proxybrazil.com/api-docs](https://proxybrazil.com/api-docs)
- Ferramentas gratuitas (Verificador IPv6, Meu IP, Conversor): [proxybrazil.com/ferramentas](https://proxybrazil.com/ferramentas)
- Glossário técnico: [proxybrazil.com/glossario](https://proxybrazil.com/glossario)

---

## 1. curl (HTTP, SOCKS5 e verificação DNS AAAA)

```bash
# HTTP
curl -x http://USUARIO:SENHA@HOST:PORTA https://api.ipify.org?format=json

# SOCKS5 com resolução DNS no proxy (recomendado para IPv6)
curl --socks5-hostname USUARIO:SENHA@HOST:PORTA https://api64.ipify.org?format=json

# Verificar suporte IPv6 (registro AAAA) no domínio de destino
nslookup -type=AAAA exemplo.com
```

## 2. Python (`httpx`)

```python
import httpx

proxy_url = "http://USUARIO:SENHA@HOST:PORTA"

with httpx.Client(proxy=proxy_url, timeout=15.0) as client:
    response = client.get("https://api.ipify.org?format=json")
    print(response.json())
```

## 3. Node.js (`fetch` + `undici` ProxyAgent)

```js
import { ProxyAgent } from "undici";

const dispatcher = new ProxyAgent("http://USUARIO:SENHA@HOST:PORTA");
const res = await fetch("https://api.ipify.org?format=json", { dispatcher });
console.log(await res.json());
```

---

## Canais oficiais

- YouTube: [@proxybrazilofc](https://www.youtube.com/@proxybrazilofc)
- Instagram: [@proxybrazilofc](https://www.instagram.com/proxybrazilofc/)
- Threads: [@proxybrazilofc](https://www.threads.com/@proxybrazilofc)
- X: [@proxybrazilofc](https://x.com/proxybrazilofc)
- TikTok: [@proxybrazil](https://www.tiktok.com/@proxybrazil)
- Reddit: [r/proxybrazil](https://www.reddit.com/r/proxybrazil/)
- Trustpilot: [trustpilot.com/review/proxybrazil.com](https://www.trustpilot.com/review/proxybrazil.com)

Operado por **JF Negócios Digitais Ltda** (CNPJ `33.949.135/0001-57`) · Suporte técnico 24/7 em português: `contato@proxybrazil.com`
