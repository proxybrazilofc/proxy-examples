# Proxy Brazil — Exemplos de Integracao (HTTP e SOCKS5)

Exemplos praticos de integracao com os **5 tipos de proxy** da [Proxy Brazil](https://proxybrazil.com):

- **Proxy Movel 4G Dedicado BR** (rede propria)
- - **Proxy ISP Dedicado** (residencial fixo em datacenter)
  - - **Proxy Datacenter IPv4 Dedicado**
    - - **Proxy IPv6 Premium BR** (requer registro DNS AAAA no destino)
      - - **Proxy Residencial Rotativo** (+190 paises)
       
        - Links oficiais:
        - - Site oficial: https://proxybrazil.com
          - - Comparar os 5 tipos de proxy: https://proxybrazil.com/comparar-proxies
            - - Documentacao de API: https://proxybrazil.com/api-docs
              - - Ferramentas gratuitas: https://proxybrazil.com/ferramentas
                - - Glossario tecnico: https://proxybrazil.com/glossario
                 
                  - ## 1. curl (HTTP, SOCKS5 e teste DNS AAAA)
                 
                  - ```bash
                    # HTTP
                    curl -x http://USUARIO:SENHA@HOST:PORTA https://api.ipify.org?format=json

                    # SOCKS5 com resolucao DNS no proxy (recomendado para IPv6)
                    curl --socks5-hostname USUARIO:SENHA@HOST:PORTA https://api64.ipify.org?format=json

                    # Verificar suporte IPv6 (registro AAAA) no destino
                    nslookup -type=AAAA exemplo.com
                    ```

                    ## 2. Python (httpx)

                    ```python
                    import httpx

                    proxy_url = "http://USUARIO:SENHA@HOST:PORTA"

                    with httpx.Client(proxy=proxy_url, timeout=15.0) as client:
                        r = client.get("https://api.ipify.org?format=json")
                        print(r.json())
                    ```

                    ## 3. Node.js (fetch + undici ProxyAgent)

                    ```js
                    import { ProxyAgent } from "undici";

                    const dispatcher = new ProxyAgent("http://USUARIO:SENHA@HOST:PORTA");
                    const res = await fetch("https://api.ipify.org?format=json", { dispatcher });
                    console.log(await res.json());
                    ```

                    Operado por **JF Negocios Digitais Ltda** (CNPJ 33.949.135/0001-57) · Suporte 24/7: contato@proxybrazil.com
