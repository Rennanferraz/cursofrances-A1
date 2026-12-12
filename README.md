# Curso de Francês A1

Plataforma web de apoio ao aprendizado de francês nível A1, desenvolvida para um cliente real (professor de francês). O projeto consiste em uma Single Page Application (SPA) leve, focada em dispositivos móveis, com lições interativas, exercícios de fixação e acompanhamento de progresso.

## Demonstração e Proteção de Conteúdo

Este repositório público serve como portfólio técnico. O conteúdo pedagógico real (textos, exercícios e áudios) é de propriedade exclusiva do cliente e não está distribuído aqui. A demonstração pública utiliza dados fictícios criados para demonstrar a funcionalidade da plataforma. A versão de produção com o conteúdo real é mantida em ambiente privado e protegido por autenticação.

- **Demonstração pública:** [Inserir link do GitHub Pages / Cloudflare Pages aqui]
- **Documentação técnica e de produto:** [docs/case-study.md](docs/case-study.md)

## Visualização

![Tela Inicial](assets/images/screenshot-home.png)
*(Substitua por um GIF curto navegando pelo app, se possível)*

## Meu Papel

Atuei no projeto de ponta a ponta, sendo responsável por:
- **Arquitetura Front-end:** Definição da estrutura SPA estática e do modelo de dados em JSON para permitir que o cliente atualizasse o conteúdo sem conhecimentos técnicos.
- **UI/UX Design:** Criação de uma interface responsiva e mobile-first, desenhada para reduzir a fricção no estudo de idiomas.
- **Desenvolvimento:** Implementação da lógica de renderização das lições e do sistema de exercícios interativos em JavaScript puro.
- **Infraestrutura e Segurança:** Configuração do pipeline de deploy e implementação de camadas de proteção de acesso ao conteúdo proprietário.

## Stack Técnica

- **Front-end:** HTML5 semântico, CSS3 (Flexbox/Grid) e JavaScript (Vanilla ES6+).
- **Dados:** JSON estruturado para separação entre lógica e conteúdo.
- **Hospedagem e CI/CD:** GitHub Pages (demonstração) e Cloudflare Pages (produção).
- **Segurança:** Cloudflare Access para restrição de acesso ao ambiente de produção.

## Funcionalidades

- Trilhas de aprendizado organizadas por unidades e níveis de dificuldade.
- Exercícios interativos de múltipla escolha e preenchimento de lacunas.
- Lógica de feedback visual imediato (acertos e erros).
- Interface responsiva e otimizada para uso em smartphones.
- Separação arquitetural entre código-fonte e conteúdo didático.

## Como executar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/Rennanferraz/cursofrances-A1.git
   ```
2. Abra o arquivo `index.html` em qualquer navegador moderno.
3. Não é necessário servidor local ou processo de build, pois os dados são carregados via arquivo JSON local.

## Estrutura do Repositório

```text
/
├── index.html               # Página principal
├── assets/
│   ├── css/
│   │   └── style.css        # Estilos da aplicação
│   ├── js/
│   │   └── app.js           # Lógica da SPA e renderização
│   └── images/              # Screenshots e assets visuais
├── data/
│   └── demo-lessons.json    # Dados fictícios para a demonstração
├── docs/
│   ├── case-study.md        # Estudo de caso do projeto
│   └── architecture.md      # Decisões arquiteturais
├── README.md
├── LICENSE
└── .gitignore
```

## Decisões Técnicas e Desafios

- **Por que SPA estática em vez de React/Vue?** Como o projeto tinha o objetivo de ser extremamente leve e de fácil manutenção pelo cliente, optei por JavaScript puro e uma arquitetura de renderização simples. Isso eliminou a necessidade de um processo de build complexo (Node.js/Webpack) e garante um tempo de carregamento quase instantâneo.
- **Separação Código/Conteúdo:** O maior desafio foi criar uma estrutura de dados em JSON flexível o suficiente para abrigar diferentes tipos de exercícios sem inflar o código JavaScript. A solução adotada permite que novas lições sejam adicionadas alterando apenas o arquivo de dados.
- **Proteção de Propriedade Intelectual:** Implementação de uma arquitetura de dois ambientes (público com dados fictícios e privado com dados reais) para alinhar a necessidade de portfólio do desenvolvedor com a segurança comercial do cliente.

## Licença

O código-fonte está licenciado sob a MIT License. O conteúdo pedagógico e a marca do curso não estão incluídos nesta licença e permanecem propriedade exclusiva do cliente. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

## Contato

- [Rennan Ferraz](https://github.com/Rennanferraz)
- [LinkedIn](https://www.linkedin.com/in/rennanferrazraposo/)
