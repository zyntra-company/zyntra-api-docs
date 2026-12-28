# 🚀 Zyntra API — Documentação Oficial

API REST multifuncional com **741 rotas registradas**, reunindo Inteligência Artificial, Downloads & Mídia, Canvas & Imagens, Consultas Públicas, Buscas, Games & Perfis, Ferramentas e Dev Tools.

## 🔗 Links e Recursos

| Recurso | URL |
| --- | --- |
| **Base URL** | `https://zyntra-api-eosin.vercel.app` |
| **Status / Painel** | https://zyntra-api-eosin.vercel.app/ |
| **Documentação Interativa** | https://zyntra-api-eosin.vercel.app/docs |
| **Resumo para IAs (`llms.txt`)** | https://zyntra-api-eosin.vercel.app/llms.txt |
| **Regras para Crawlers (`robots.txt`)** | https://zyntra-api-eosin.vercel.app/robots.txt |
| **Sitemap** | https://zyntra-api-eosin.vercel.app/sitemap.xml |
| **SDK Oficial (Node.js)** | https://www.npmjs.com/package/@zyntra-company/zyntra-api |
| **Especificação OpenAPI** | https://zyntra-api-eosin.vercel.app/openapi.json |
| **Lista Completa de Endpoints** | [`DOCUMENTATION.md`](https://github.com/zyntra-company/zyntra-api-docs/blob/main/DOCUMENTATION.md) |

---

## 🔐 Autenticação

As requisições autenticadas aceitam a chave de API via header (use sempre sua própria chave; nunca exponha chaves reais em repositórios públicos):

- **Header `x-api-key`:** `x-api-key: zyn_SUA_API_KEY`
- **Header `Authorization`:** `Authorization: Bearer zyn_SUA_API_KEY`

---

## ⚡ Exemplos Rápidos

### cURL (`x-api-key`)

```bash
curl "[https://zyntra-api-eosin.vercel.app/v1/ai/chat?prompt=Ola](https://zyntra-api-eosin.vercel.app/v1/ai/chat?prompt=Ola)" \
  -H "x-api-key: zyn_SUA_API_KEY"
```

### cURL (`Authorization: Bearer`)

```bash
curl "[https://zyntra-api-eosin.vercel.app/v1/games/steam/promocoes?limit=5](https://zyntra-api-eosin.vercel.app/v1/games/steam/promocoes?limit=5)" \
  -H "Authorization: Bearer zyn_SUA_API_KEY"
```

### JavaScript / Node.js (`fetch`)

```javascript
const baseUrl = '[https://zyntra-api-eosin.vercel.app](https://zyntra-api-eosin.vercel.app)';

const res = await fetch(`${baseUrl}/v1/consultas/cep?cep=01001000`, {
  headers: {
    'x-api-key': 'zyn_SUA_API_KEY'
  }
});

const data = await res.json();
console.log(data);
```

---

## 📦 SDK Oficial (Node.js)

Instale o pacote oficial da Zyntra API via npm para integrar qualquer uma das 741 rotas no seu projeto Node.js:

```bash
npm install @zyntra-company/zyntra-api
```

- **Pacote no npm:** https://www.npmjs.com/package/@zyntra-company/zyntra-api

### Uso Básico com o SDK

```javascript
import { ZyntraAPI } from '@zyntra-company/zyntra-api';

const zyntra = new ZyntraAPI('zyn_SUA_API_KEY');

// Exemplo 1: Consulta de CEP (GET)
const cep = await zyntra.get('/v1/consultas/cep', { cep: '01001000' });
console.log(cep);

// Exemplo 2: Chat com IA (GET)
const resposta = await zyntra.get('/v1/ai/chat', { prompt: 'Olá, Zyntra!' });
console.log(resposta);
```

---

## 📚 Categorias e Endpoints (741 rotas)

| Categoria | Rotas | Descrição |
| --- | :---: | --- |
| **Inteligência Artificial** | 29 | Chat, geração de texto, resumo, tradução, código, imagens e síntese de voz (TTS). |
| **Downloads & Mídia** | 42 | Processamento e consulta de mídia e arquivos (YouTube, TikTok, Instagram, MediaFire, HappyMod). |
| **Canvas & Imagens** | 299 | Geração e composição de logos estilizadas, banners, cards animados, figurinhas e recursos visuais. |
| **Consultas** | 38 | Dados públicos e autorizados: CEP, CNPJ, bancos, FIPE, DDD, feriados, ISBN, NCM, placas e taxas. |
| **Buscas & Pesquisa** | 114 | Pesquisa na web, imagens, repositórios, notícias, bolsa/cripto, clima e scrapers diversos. |
| **Games & Perfis** | 115 | Jogos, esportes, entretenimento (Steam, Minecraft, Free Fire, Chess.com, Pokémon, animes, filmes, futebol). |
| **Ferramentas** | 101 | QR Code, Base64, Hash, AES, JWT, validações (CPF/CNPJ/cartão), geradores, PIX, imagens e redes sociais. |
| **Internet & Developer Tools** | 3 | WHOIS, status HTTP, cálculo CIDR e utilidades técnicas para desenvolvedores. |

---

## 🤖 Guia Rápido para IAs e Agentes

Ao gerar integrações com a **Zyntra API**, siga estas convenções:

1. Utilize sempre a base URL `https://zyntra-api-eosin.vercel.app`.
2. Prefira consultar o [`openapi.json`](https://zyntra-api-eosin.vercel.app/openapi.json) ou o [`llms.txt`](https://zyntra-api-eosin.vercel.app/llms.txt) para leitura automatizada e estruturada.
3. Envie a autenticação no header `x-api-key: zyn_...` ou `Authorization: Bearer zyn_...`.
4. Parâmetros marcados com `*` na documentação completa são **obrigatórios**.
5. Consulte a lista detalhada de todos os 741 endpoints no arquivo [`DOCUMENTATION.md`](https://github.com/zyntra-company/zyntra-api-docs/blob/main/DOCUMENTATION.md).
6. Rotas com múltiplos aliases aceitam qualquer um dos nomes listados na coluna **Parâmetros** (ex.: `prompt`, `q` ou `text`).

---

## ⚠️ Uso Responsável

- Não versione nem compartilhe chaves `zyn_...` em código público.
- Respeite os termos de uso das plataformas e os direitos aplicáveis ao consumir rotas de mídia, downloads e consultas.

---

Feito com ❤️ para desenvolvedores e agentes de IA.
