# Agrinho-2026
Descrição do Projeto
Este projeto consiste em uma aplicação web interativa e responsiva que apresenta as principais vertentes econômicas e sociais da agricultura no município de Rio Azul, no Paraná. Utilizando um design minimalista, elegante e temático, a plataforma funciona como um mapa mental digital. Os usuários podem explorar seis pilares essenciais da região (Cultura do Fumo, Diversificação, Cooperativismo, Fruticultura, Agricultura Familiar e Inovação) através de blocos clicáveis que abrem janelas modais com informações detalhadas.

O grande diferencial da interface é a sua experiência visual imersiva: o fundo da página reage dinamicamente ao movimento do cursor do mouse, e elementos gráficos da fauna agrícola flutuam suavemente, criando um ambiente vivo que remete ao campo.

🎯 Objetivos
Valorização Regional: Divulgar e homenagear a força do trabalho rural e a relevância econômica da agricultura de Rio Azul.

Acessibilidade de Informação: Transformar dados agrícolas e econômicos em uma experiência visualmente intuitiva, didática e de fácil consumo para qualquer cidadão ou estudante.

Interatividade Baseada em UX/UI: Aplicar conceitos modernos de experiência do usuário (UX) por meio de microinterações, transições suaves e efeitos visuais (gradients dinâmicos) que mantêm o visitante engajado.

Desempenho Light-weight: Construir uma aplicação leve, de carregamento rápido e sem dependência de bibliotecas ou frameworks pesados.

🛠️ Tecnologias Utilizadas
O projeto foi desenvolvido utilizando o conceito de Vanilla Web Development (fazer tudo puramente com as linguagens nativas da web, sem frameworks como React ou Bootstrap), o que garante máxima performance:

HTML5: Estruturação semântica de toda a página, organização dos blocos de conteúdo (nós do mapa mental) e da estrutura do modal/pop-up.

CSS3 (Avançado):

Layouts Modernos: Uso de Flexbox e posicionamento estratégico absoluto para criar o formato de "teia" do mapa mental.

Variáveis CSS (Custom Properties): Utilizadas para capturar as coordenadas do mouse em tempo real e atualizar o fundo dinamicamente.

Animações (@keyframes): Criação do efeito de balanço suave das plantas decorativas ao fundo.

Efeitos de Vidro/Desfoque: Uso de backdrop-filter: blur() na sobreposição do modal para dar sofisticação visual.

Tipografia Importada: Integração com o Google Fonts utilizando as fontes Great Vibes (cursiva elegante), Playfair Display (serifada imponente) e Poppins (sem serifa, excelente para leitura).

JavaScript (Vanilla):

Manipulação de DOM: Funções para abrir e fechar o modal injetando dinamicamente os textos correspondentes a cada tema.

Event Listeners: Captação do movimento do mouse (mousemove) para alimentar as variáveis do CSS e gerar o efeito de iluminação interativa em tempo real.

Gestão de Estado de UI: Controle do fechamento de janelas ao clicar fora da caixa de diálogo (stopPropagation).
