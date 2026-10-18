# Changelog - Painel Financeiro

Todas as versoes significativas sao documentadas aqui.
Formato: [vX.Y.Z] - YYYY-MM-DD

---

## [v1.7.1] - 2026-10-18

### Removido
- App OCTA (pasta `octa/`) retirado deste repositorio: agora fica so no repositorio proprio GESTAO 3D
  (https://github.com/exodus14-code/GESTAO-3D, versao v1.0.0)

### Manutencao
- `.gitignore` ignora a pasta `octa/` (copia local de trabalho) no lugar dos mapas do build

---

## [v1.7.0] - 2026-10-18

### Adicionado
- Novo app OCTA na pasta `octa/`: gestao de um negocio de impressao 3D (PWA em portugues, celular primeiro)
- Etapa 1 - Precificacao: assistente de primeiro acesso, configuracoes, impressoras, materiais, produtos com ficha tecnica, custo por peca, preco por canal, simulador e calculadora rapida
- Etapa 2 - Estoque: locais e movimentacoes, compra de material com custo medio, registrar producao, venda rapida, alertas e "O que imprimir"
- Etapa 3 - Parceiros: expositores, mix, instalacao, reposicao, visita de acerto em 5 passos, comprovante, pendencias, agenda, desempenho e termo de consignacao
- Etapa 4 - Pedidos e clientes: orcamento, Kanban de etapas, sinal e saldo, cancelamento, mensagens de WhatsApp e ficha do cliente
- Etapa 5 - Inicio, relatorios e backup: painel do dia e do mes, relatorios por periodo (canal, produto, parceiro, materiais, dinheiro que entrou, receita do ano e limite do MEI), CSV para o Excel, backup e restauracao
- Dados de exemplo com os Exemplos A a G da especificacao (conferidos ao centavo)
- Sincronizacao opcional na nuvem (Supabase) e 298 testes automatizados

### Documentacao
- `octa/ESPECIFICACAO.md`, `octa/DECISOES.md` (72 decisoes), `octa/CONVENCOES.md` e `octa/NUVEM.md`

### Manutencao
- `.gitignore` para os arquivos `desktop.ini` do Google Drive, configuracao local e mapas do build

---

## [v1.6.0-junho] - 2026-06-11

### Adicionado
- Botao Editar em cada linha da tabela de posicoes (edita sem precisar excluir e recriar)
- Toggle BRL/USD no cabecalho do Portfolio para ver valores em Real ou Dolar
- Conversao automatica usando cotacao ao vivo ao alternar moeda
- Aba "DeFi Yields" com top 5 stable pools do DeFiLlama (APY atual, media 30d, TVL)

### Removido
- BTC e HYPE removidos dos graficos, alertas e estrategias padrao
- Migracoes automaticas limpam entradas antigas de BTC/HYPE no localStorage
- Aba Briefing simplificada: sem noticias macro/Brasil, apenas oportunidades DeFi

### Melhorias
- Formulario de posicao reutilizado para edicao (preserva data de entrada e ID original)
- Filtro de qualidade nas pools DeFi: TVL > $1M, sem risco de impermanent loss
- Toast de confirmacao ao alternar moeda de exibicao

---

## [v1.5.0] - 2026-05-27

### Melhorias visuais (UX/UI Enterprise Premium)
- Fonte Inter importada (padrao Stripe, Linear, Vercel, GitHub)
- Logo SVG com icone de chart + gradiente azul/ciano
- Badge "AO VIVO" pulsando no header
- Subtitulo "Portfolio Dashboard" na marca
- Icones SVG nos botoes de acao (relogio, lua, sino)
- Navegacao underline estilo Linear/Stripe (substituiu tabs coloridas)
- KPI cards com linha gradiente no topo e glow no hover
- H2 com barra azul + linha separadora fade lateral
- Tabela com header sticky, primeira coluna em destaque
- FX cards com icone circular e variacao em pilula colorida
- Dialog com sombra ambiente azul e backdrop blur aumentado
- Background com gradiente radial refinado + suporte a font-features
- Scrollbar customizada + selecao de texto com cor primaria
- Versao atualizada para v1.5.0

---

## [v1.4.0] - 2026-05-21

### Adicionado
- Gráfico de evolução do patrimônio (linha temporal com mín/máx/atual)
- Sistema de snapshot diário automático do valor total do portfólio
- Comparação com benchmarks (CDI, IBOV, S&P500, BTC)
- Integração com APIs: BCB SGS (CDI), CoinGecko (BTC), Stooq (IBOV/S&P500)
- Cache diário de benchmarks no localStorage
- Auto-fetch de benchmarks ao carregar a página

### Versões intermediárias
- v1.2.0 e v1.3.0: incrementos de funcionalidade

---

## [v1.1.0] - 2026-05-10

### Adicionado
- Arquivo `painel.html` integrado ao repositorio (versao enviada pelo usuario)
- CHANGELOG.md para rastreamento de versoes
- CLAUDE.md com instrucoes do projeto

### Versoes existentes no repo
- `index.html` - versao principal com PWA (service worker, manifest)
- `painel-v3.html` - painel completo com alertas, portfolio e briefing
- `painel-v2.html` - versao anterior
- `painel-windows.html` - versao adaptada para Windows
- `painel.html` - versao base

---

## [v1.0.0] - 2026-05-05

### Adicionado
- Dashboard financeiro inicial
- Cotacoes ao vivo via CoinGecko (BTC, ETH, SOL, HYPE)
- Taxa USD/BRL via AwesomeAPI
- Sistema de alertas com notificacoes do navegador
- Portfolio com calculo de P&L
- Briefing de noticias editavel
- Dados persistidos no localStorage
- PWA com service worker
