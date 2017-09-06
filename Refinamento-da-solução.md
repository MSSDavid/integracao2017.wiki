## Definição da estrutura de dados utilizada para o armazenamento das informações

### Páginas
O website ficará dividido em duas páginas (divisões) principais com todos os conteúdos do site:
* **Página Inicial**
* **Wiki**

### Página Inicial
Na página inicial será mostrado um recurso interativo para visualização das informações, esse recurso será um círculo interativo que lembra um gráfico em pizza, ele estará dividido pelas áreas definidas pelo PPC.  
Abaixo do círculo será mostrada uma apresentação inicial do que é o curso de Engenharia de Software na UFG.  
Apertando em alguma área do círculo, será exibido abaixo do mesmo (substituindo a apresentação inicial) o conteúdo dessas áreas, esse conteúdo pode estar divididos em tópicos ou não, e pode também possuir vídeos ou imagens.

### Wiki
A wiki será uma página que irá mostrar todas as áreas e divisões das informações do site (PPC, tópicos, etc) no formato de tópicos, exibindo subdivisões com os conteúdos relativos a cada tópico. Essas informações aparecerão como um "sumário" ao lado esquerdo da página da Wiki. Apertando em algum dos conteúdos do tópico, será exibido o conteúdo completo desse assunto no lado direito da tela da Wiki, a estrutura é baseada em websites como o Wikipédia e a documentação do PHPUnit, ambos ilustrados abaixo:

![wikipedia](https://user-images.githubusercontent.com/19656573/30088643-0444b8aa-927e-11e7-83b1-0bb65cf6af51.PNG)

![phpunit-doc](https://user-images.githubusercontent.com/19656573/30088666-26f2f376-927e-11e7-8d58-c53020b9cc82.PNG)

### Visão do Swebok
O site terá uma opção tanto dentro da página inicial, quanto dentro da Wiki para escolher entre a visão padrão do curso ou a visão do Swebok (das áreas do Swebok). 
Quando escolhida essa opção na página inicial, o círculo interativo será reorganizado de acordo com as áreas do Swebok, mas irá funcionar da mesma maneira. Abaixo do círculo será apresentado e explicado em alto nível o que é o Swebok, e a sua importância para o curso.  
Quando escolhida essa opção na Wiki, o índice ("sumário") será reorganizado de acordo com as áreas do Swebok, e também irá continuar funcionando da mesma maneira.

### Pesquisa
A pesquisa irá fazer uma busca nas palavras chaves armazenadas em um arquivo JSON, resultando em uma coleção de tópicos encontrados com a palavra chave buscada, cada tópico irá levar à uma página com o conteúdo completo do mesmo. Uma exemplificação desse arquivo é apresentada abaixo:

>
    {
    "topicos": [
        {
        "titulo": "Computação e Sociedade",
        "descricao": "É uma disciplina do primeiro período que trata da história da computação, a ética, e dentre outros conceitos sociais que não são tratados na maioria das outras disciplinas",
        "url": "computacao-e-sociedade",
        "palavras-chaves": ["etica", "computação e sociedade", "historia da computacao", "sociedade"],
        "area": "disciplinas",
        "area-swebok": ""
        },
        {
        "titulo": "Aptidão do Instituto de Informática",
        "descricao": "O curso de Engenharia de Software é ministrado pelo Instituto de Informática, criado em 1983, com bastante tradição, inovação e resultados.",
        "url": "aptidao-do-instituto-de-informatica",
        "palavras-chaves": ["inf", "instituto", "historia do curso", "direçao", "coordenacao", "estrutura", "local", "local de aulas", "orgao"],
        "area": "Estrutura",
        "area-swebok": ""
        }
    ]
    }

Os resultados encontrados irão ser mostrados ao lado direito dentro da estrutura da Wiki (com o índice do lado esquerdo), e os mesmos serão organizados de forma similar em que o Google, Bing, etc exibem seus resultados.  
Quando clicado em algum resultado, a página será redirecionada para uma outra página contendo o conteúdo do resultado selecionado. Esta página será exibida também ao lado direito dentro da estrutura da Wiki.
