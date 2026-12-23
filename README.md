# ASP (Maia): assistente pessoal com agente de IA

Comecei com uma pergunta: e se um assistente, além de conversar, fizesse coisas de verdade no meu computador e na nuvem?

Daí saiu a Maia, uma aplicação full stack que junta o Google Gemini com a execução de scripts Python. Usando function calling, ela mexe na minha agenda, pesquisa dados em tempo real e organiza meus arquivos locais.

## O que ela faz

Ela executa comandos de shell e gerencia arquivos locais, com filtros de segurança.

Cuida da agenda pelo Google Calendar, com OAuth 2.0. Eu digo "marca uma reunião amanhã às 14h" e ela agenda, entendendo datas relativas como "próxima quinta-feira".

Para não ficar presa à data de treino do modelo, busca notícias, cotações e outros dados atuais pela Google Custom Search API.

E guarda notas, listas e lembretes num CRUD local em JSON, que continua lá de uma sessão para outra.

## Stack

| Parte | O que usei |
|---|---|
| Backend | Python com FastAPI, que escolhi pela velocidade e pelos endpoints assíncronos. O código separa a lógica do agente, a autenticação e as ferramentas. |
| Frontend | Next.js com TypeScript |
| Visual | Tailwind CSS em modo escuro e Three.js (@react-three/fiber) com elementos 3D no fundo |
| IA | Google Generative AI SDK, com o modelo Gemini Flash (`gemini-flash-latest`) |

## Como rodar

Se quiser testar a Maia ou usar o código como base para o seu próprio assistente, o caminho é este.

### 1. Clone e instale o backend

```bash
git clone https://github.com/umdevbaiano/ASP-Software.git
cd ASP-Software
pip install -r requirements.txt
```

### 2. Configure as chaves

Você vai precisar de chaves do Google Cloud. Crie um arquivo `.env` na raiz com estas variáveis:

- `GEMINI_API_KEY`, para o modelo;
- `GOOGLE_SEARCH_API_KEY`, para as buscas na web;
- `GOOGLE_SEARCH_ENGINE_ID`, o ID do seu mecanismo de busca personalizado;
- `JWT_SECRET_KEY`, usada na autenticação.

Para o calendário funcionar, coloque na pasta `data/` o `credentials.json` do seu próprio projeto no Google Cloud (OAuth, tipo app Desktop).

### 3. Suba os dois lados

Backend:

```bash
python maia.py
```

O servidor sobe em `http://127.0.0.1:8000`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Depois é só abrir `http://localhost:3000` no navegador.

## Estrutura do projeto

```
/
├── .env                  # segredos (crie localmente, não versione)
├── maia.py               # inicia o backend
├── requirements.txt      # dependências Python
├── data/                 # persistência (JSONs e tokens)
├── src/                  # código do backend
│   ├── api.py            # servidor FastAPI
│   ├── core_agent.py     # lógica do agente
│   └── tools/            # ferramentas (Calendar, System, Web, Persistence)
└── frontend/             # projeto Next.js
    ├── src/app/page.tsx  # interface de chat
    └── ...
```

## Próximos passos

O projeto continua mudando. Algumas ideias que estou explorando:

- [ ] Trocar o JSON por um banco de dados de verdade (PostgreSQL).
- [ ] Login com reconhecimento facial.
- [ ] Transformar o módulo de notas num habit tracker completo.

## Antes de usar

Na primeira vez que você pedir um agendamento, o terminal do backend mostra um link de autorização. Abra o link, autorize e cole o código de volta no terminal.

A Maia tem permissão para executar comandos no seu computador. Existem filtros de segurança, mas use com cuidado.

## Licença

MIT, veja o arquivo [LICENSE](LICENSE). Fique à vontade para contribuir ou usar como base para o seu próprio assistente.

Samuel Miranda