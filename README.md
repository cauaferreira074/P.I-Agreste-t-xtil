# Carcará Ponto a Ponto

Projeto Integrador de Análise e Desenvolvimento de Sistemas da Faculdade Senac Pernambuco. A aplicação ajuda confecções do Agreste a acompanhar o pedido de um lojista ou revendedor: o que está em produção, o que está pronto para envio e o que já foi entregue.

[Interface publicada no GitHub Pages](https://cauaferreira074.github.io/P.I-Agreste-t-xtil/) · [Repositório do projeto](https://github.com/cauaferreira074/P.I-Agreste-t-xtil)

## Como usar

1. Crie uma conta ou entre com o e-mail e a senha cadastrados.
2. Em **Pedidos**, registre o cliente, a quantidade e o prazo. Use essa tela para pesquisar, editar ou excluir pedidos e atualizar a etapa de fabricação.
3. Em **Produção**, consulte o andamento: recebido → corte → costura → acabamento → conferência → pronto.
4. Em **Logística**, localize o pedido pronto e registre o andamento: aguardando expedição → separação → conferência → despachado → em transporte → entregue. A equipe informa as mudanças de etapa.
5. Em **Estoque**, cadastre tecidos por cor e metragem. Registre entradas e saídas para consultar o saldo, o histórico e os alertas de estoque baixo.

O **Dashboard** resume a operação. **Relatórios** apresenta gráficos de pedidos, produção, logística e estoque. **Notificações** reúne avisos; **Configurações** reúne preferências e dados do perfil.

## Tecnologias e armazenamento

A interface usa React, JavaScript e CSS, com Vite para desenvolvimento e build, React Router DOM para navegação e Recharts para gráficos.

O back-end já está integrado ao banco de dados. A primeira versão da interface utilizava `localStorage`. A relação de telas conectadas ao servidor, a tecnologia do banco e as instruções de execução do back-end não constam no material técnico disponível. Os comandos abaixo iniciam somente a interface.

## Executar a interface

Pré-requisitos: Node.js e npm. Com Git instalado, execute:

```bash
git clone https://github.com/cauaferreira074/P.I-Agreste-t-xtil.git
cd P.I-Agreste-t-xtil/Front-princ
npm install
npm run dev
```

Abra o endereço indicado pelo Vite no terminal. Para gerar a versão de produção, execute `npm run build` na mesma pasta. Os arquivos ficam em `dist/`. Para conferir o build localmente, execute `npm run preview`.

## Conferência manual

Use dados de demonstração. Cadastre um pedido, altere a etapa para costura e confira o número em Produção. Marque o pedido como pronto e acompanhe-o em Logística até a entrega. Para conferir o estoque, registre uma entrada e uma saída do mesmo tecido e compare o saldo com o histórico.

Para verificar a persistência de um módulo, confirme com o responsável técnico que ele está conectado ao back-end. Salve um registro pela tela, confira sua gravação no banco e volte a consultá-lo pela aplicação. Recarregar a página, por si só, também preserva dados locais e não comprova integração.

## Equipe

Projeto desenvolvido pela equipe Carcará Ponto a Ponto. Cauã Gabriel Ferreira foi o responsável principal pelo front-end. A especificação dos requisitos faz parte do documento do Projeto Integrador.
