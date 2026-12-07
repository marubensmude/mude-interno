# Central de Sistemas — Mude Imóveis

Site raiz de `business.imoveismude.com.br`.
Serve como hub de acesso para todos os sistemas web da Mude Imóveis.

## Sistemas publicados

| Sistema | Endereço | Público |
|---|---|---|
| Six Main Points | /six-main-points/ | Cliente |
| Ficha de Simulação | /simulador-mude/ficha.html | Cliente |
| Central de Leads | /mude-leads/ | Equipe |
| Sistema de Propostas | https://mude-propostas.netlify.app/ | Equipe |
| Simulador de Financiamento | /simulador-mude/ | Equipe |
| Mude Registro (ITBI, escritura e registro) | /mude-registro/ | Equipe |
| Mude Radar (curadoria de mercado) | /radar-mude/ | Exclusivo (Mário) |
| Autorização de Vendas | /autorizacao-mude/ | Cliente |
| Autorização Interna | /autorizacao-interna/ | Equipe |
| Gerenciador de Autorizações | /autorizacao-interna/gerenciador.html | Equipe |
| Painel de Certidões | /painel-certidoes-mude_2.html/ | Equipe |
| Gerador de QR Code | /ferramentas/gerador-qrcode.html (arquivo neste repositório) | Equipe |
| Mude Avaliações (PTAM) | /mude-avaliacoes/ | Exclusivo (Mário) |
| Assinatura e Protocolo (painel) | https://assinatura.imoveismude.com.br/admin (atalho: /assinatura/) | Exclusivo (Mário) |
| Verificar Autenticidade | https://assinatura.imoveismude.com.br/verificar (atalho: /verificar/) | Cliente |


## DNS
`business.imoveismude.com.br` → CNAME → `marubensmude.github.io` (Cloudflare, proxy DESATIVADO)

## Observação sobre Assinatura e Protocolo
O sistema roda num Cloudflare Worker (precisa de servidor, banco KV e envio de e-mail), então fica em
`assinatura.imoveismude.com.br`. Este site só traz os cards e os atalhos `/assinatura/` e `/verificar/`, que redirecionam.
