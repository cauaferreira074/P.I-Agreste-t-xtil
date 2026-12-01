# Agreste Têxtil — Frontend

Aplicação web de gestão para pequenas e médias empresas do setor têxtil, desenvolvida com React e Vite.

## Funcionalidades

- Login e cadastro de usuários no navegador.
- Dashboard com indicadores e gráficos.
- Cadastro, edição, acompanhamento e exclusão de pedidos.
- Acompanhamento das etapas de produção.
- Controle de expedição e logística.
- Cadastro e movimentação de estoque.
- Relatórios operacionais.
- Configurações e notificações.

> **Estado atual:** a aplicação utiliza `localStorage` para persistência local no navegador. A integração com uma API/backend deverá ser feita posteriormente, substituindo gradualmente essa camada local.

## Tecnologias

- React
- Vite
- React Router
- Recharts
- Lucide React

## Requisitos

- Node.js compatível com a versão do Vite definida em `package.json`.
- npm.

## Como executar localmente

Na pasta `Front-princ`, execute:

```bash
npm install
npm run dev
```

O Vite exibirá no terminal o endereço local para abrir no navegador.

## Verificação de produção

```bash
npm run build
npm run preview
```

## Estrutura de pastas

```text
Front-princ/
├── public/                 # Imagens e arquivos públicos
├── src/
│   ├── assets/             # Recursos importados pelo código
│   ├── components/
│   │   ├── charts/         # Componentes de gráficos
│   │   ├── logistics/      # Componentes de acompanhamento logístico
│   │   └── orders/         # Componentes de acompanhamento de pedidos
│   ├── pages/
│   │   ├── auth/           # Login e cadastro
│   │   └── ...             # Telas do sistema
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Publicação no GitHub Pages

A configuração `base` do Vite utiliza o caminho `/P.I-Agreste-t-xtil/`. Preserve esse valor ao publicar o frontend no GitHub Pages.

## Observações importantes

- Os dados armazenados no `localStorage` pertencem ao navegador e não são compartilhados entre dispositivos.
- Não armazene senhas reais ou credenciais sensíveis no frontend.
- O arquivo `.env` não deve ser versionado. Variáveis `VITE_*` são expostas ao código entregue ao navegador e não devem conter segredos.
- O workflow de publicação do repositório principal fica fora desta pasta; esta organização não altera arquivos externos ao `Front-princ`.
