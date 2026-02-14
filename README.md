⚡ Bot Cripto - Estação de Trading Algorítmico Desktop

Este repositório serve como documentação técnica e portfólio para o Bot Cripto, uma aplicação desktop profissional desenvolvida por mim para automação de trading no mercado de criptomoedas (Binance).

Nota: Este é um software comercial de código fechado. Este documento destina-se a demonstrar as competências de engenharia de software, arquitetura e tecnologias aplicadas no seu desenvolvimento.

📸 Veja o Projeto em Ação

Para visualizar imagens da interface, gráficos em tempo real e detalhes sobre a jornada de desenvolvimento, confira o meu post oficial no LinkedIn:

👉 [**Clique aqui para ver o Post no LinkedIn**](https://www.linkedin.com/posts/eder-vinicius-aguiar_softwaredevelopment-nodejs-electronjs-ugcPost-7399773124906336256-2L3m)

🚀 Funcionalidades do Sistema

O sistema foi projetado para operar 24/7 com alta resiliência e autonomia. As principais capacidades incluem:

Monitoramento em Tempo Real: Conexão direta com a API da Binance para análise contínua do par ETH/USDT (intervalo de 15m).

Motor de Decisão Inteligente: Combinação de múltiplos indicadores técnicos para entradas precisas:

RSI (Relative Strength Index) para zonas de sobrecompra/sobrevenda.

SMA (Simple Moving Average) como filtro de tendência macro (SMA 200).

Bollinger Bands (BBW) para análise de volatilidade e prevenção de riscos.

Gestão de Risco Automatizada: Implementação de Stop-Loss dinâmico e sistema de "Cooldown Inteligente" que pausa operações após perdas ou em momentos de instabilidade extrema.

Dashboard Profissional: Interface gráfica (Dark Mode) desenvolvida para visualização clara de lucros, trades e diagnósticos de decisão ("Por que o bot não comprou agora?").

Segurança "Client-Side": Arquitetura focada em privacidade. As chaves de API são armazenadas localmente de forma criptografada e nunca passam por servidores externos.

🛠️ Engenharia e Tecnologias

Este projeto não é apenas um script, mas uma aplicação desktop completa construída com uma arquitetura robusta:

Core & Runtime

Node.js: Utilizado para todo o processamento backend assíncrono.

Electron.js: Framework escolhido para criar a aplicação desktop nativa, gerindo processos principais (Main) e de renderização (Renderer).

Arquitetura & Design Patterns

IPC (Inter-Process Communication): Implementação de uma ponte segura de comunicação bidirecional entre a lógica do bot (Backend) e a interface do usuário (Frontend).

Multithreading: Uso de Worker Threads para executar simulações de otimização pesadas em segundo plano sem travar a interface principal.

Arquitetura Modular: Separação clara de responsabilidades entre Serviços (API Binance), Indicadores Técnicos (Cálculos Matemáticos) e Interface (Views).

Bibliotecas Chave

Axios: Para requisições HTTP de alta performance e baixa latência.

Chart.js: Renderização de gráficos financeiros interativos em tempo real.

Crypto (Node nativo): Para assinatura digital segura das requisições (HMAC SHA256).

Electron-Builder: Para compilação e criação do instalador .exe profissional para Windows.

💼 Interesse Comercial

Este software encontra-se em fase de lançamento comercial. Se tiver interesse em conhecer mais sobre o produto ou sobre as tecnologias utilizadas no seu desenvolvimento, entre em contacto.

👨‍💻 Autor

Eder Vinicius
Desenvolvedor de Software | Focado em Node.js, Electron e Soluções Complexas.

[LinkedIn](https://www.linkedin.com/in/eder-vinicius-aguiar)
