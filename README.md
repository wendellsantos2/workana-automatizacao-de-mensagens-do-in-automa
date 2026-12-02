# Projeto: Automatização de Mensagens do Instagram com IA - Dashboard de Demonstração

Este projeto é um protótipo de demonstração de um dashboard administrativo para um sistema de Inteligência Artificial que automatiza o gerenciamento de mensagens diretas no Instagram. Desenvolvido para apresentar um conceito visual e funcional, ele simula a interface que permitiria a supervisão e interação com o sistema de IA, otimizando a comunicação com seguidores e clientes.

## Funcionalidades Mocadas

Para este protótipo, todas as funcionalidades são simuladas e os dados são 100% mocados, garantindo uma experiência de demonstração completa sem a necessidade de dependências externas (banco de dados ou APIs reais).

### Principais Seções e Funcionalidades:

1.  **Visão Geral (KPIs)**:
    *   Cards de métricas que exibem indicadores chave de performance, como o número total de mensagens processadas, a porcentagem de mensagens resolvidas pela IA, o volume de mensagens escaladas para atendimento humano, tempo médio de resposta e pontuação de sentimento geral.
2.  **Mensagens Recentes**:
    *   Uma tabela interativa (que se transforma em cards em dispositivos móveis) exibe as últimas interações de mensagens. Cada entrada mostra o usuário, a mensagem original, a resposta gerada pela IA, o status da conversa (ex: "Resolvido pela IA", "Pendente Atendimento") e a data/hora.
    *   **Filtro e Busca**: Permite filtrar mensagens por categoria (ex: Suporte, Vendas) e status, além de realizar buscas por termos específicos no conteúdo das mensagens ou nomes de usuário.
3.  **Simulador de Mensagens IA**:
    *   Uma seção interativa onde o usuário pode digitar uma mensagem e simular como a IA responderia. Esta funcionalidade demonstra o potencial de processamento de linguagem natural do sistema.

## Tecnologia Utilizada

*   **Astro**: Um framework web moderno e performático, ideal para a criação de sites estáticos rápidos e dinâmicos, com a capacidade de entregar JavaScript apenas onde é realmente necessário.
*   **CSS Puro**: Estilização completa realizada com CSS moderno (Grid, Flexbox, variáveis CSS), garantindo performance e controle total sobre o design, sem a necessidade de frameworks CSS como Tailwind ou bibliotecas de UI.
*   **JavaScript (Cliente-Side)**: Utilizado para a interatividade da interface, como filtros, busca e a funcionalidade do simulador de mensagens, sem a necessidade de frameworks JavaScript complexos.

## Arquitetura e Qualidade

*   **Dados Mocados**: Todos os dados apresentados são simulados (`mocados`) diretamente no front-end (`index.astro`), garantindo um protótipo autocontido e fácil de inspecionar.
*   **Interface Profissional**: Design limpo, hierarquia tipográfica clara, bom espaçamento, estados de hover e badges de status coloridos para uma experiência de usuário intuitiva.
*   **Responsividade**: O layout é totalmente responsivo, adaptando-se perfeitamente a diferentes tamanhos de tela, desde desktops até dispositivos móveis.
*   **Pronto para Deploy na Vercel**: A estrutura do projeto é minimalista e otimizada para ser facilmente construída e implantada em plataformas como a Vercel, utilizando apenas o Astro e CSS/JS nativo.

## Como Rodar o Projeto Localmente

Para iniciar o servidor de desenvolvimento e visualizar o protótipo:

1.  **Clone o repositório** (assumindo que você baixou ou gerou os arquivos):
    ```bash
    # Se você está copiando manualmente, ignore este passo.
    # git clone <URL_DO_REPOSITORIO>
    # cd instagram-ai-automation-dashboard
    ```
2.  **Instale as dependências**:
    ```bash
    npm install
    ```
3.  **Inicie o servidor de desenvolvimento**:
    ```bash
    npm run dev
    ```

    O projeto estará disponível em `http://localhost:4321`.

4.  **Para construir o projeto para produção**:
    ```bash
    npm run build
    ```
    Isso gerará os arquivos estáticos na pasta `dist/`.

5.  **Para pré-visualizar a build de produção localmente**:
    ```bash
    npm run preview
    ```
    Isso iniciará um servidor para servir a pasta `dist/`.
