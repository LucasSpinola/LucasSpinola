<div align="center">

<img src="./assets/terminal.svg" width="100%" alt="Terminal Linux com o perfil de Lucas Spinola" />

<a href="https://www.linkedin.com/in/lucasspinola3/">
  <img src="https://img.shields.io/badge/LinkedIn-1c2128?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3Qgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiByeD0iNCIgZmlsbD0iIzBBNjZDMiIvPjxjaXJjbGUgY3g9IjciIGN5PSI2LjYiIHI9IjEuOSIgZmlsbD0iI2ZmZiIvPjxyZWN0IHg9IjUuMyIgeT0iOS42IiB3aWR0aD0iMy40IiBoZWlnaHQ9IjkuNiIgZmlsbD0iI2ZmZiIvPjxwYXRoIGQ9Ik0xMSA5LjZoMy4yVjExYy42LTEgMS44LTEuNyAzLjMtMS43IDIuNiAwIDMuNSAxLjcgMy41IDQuM3Y1LjZoLTMuNHYtNWMwLTEuMi0uMy0yLjEtMS41LTIuMXMtMS44LjktMS44IDIuMXY1SDExeiIgZmlsbD0iI2ZmZiIvPjwvc3ZnPg%3D%3D" alt="LinkedIn" />
</a>
<a href="mailto:lucasspinola3@gmail.com">
  <img src="https://img.shields.io/badge/E--mail-1c2128?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="E-mail" />
</a>
<a href="https://lattes.cnpq.br/2230852814710667">
  <img src="https://img.shields.io/badge/Lattes-1c2128?style=for-the-badge&logo=googlescholar&logoColor=4285F4" alt="Currículo Lattes" />
</a>
<a href="https://orcid.org/0009-0005-9206-8452">
  <img src="https://img.shields.io/badge/ORCID-1c2128?style=for-the-badge&logo=orcid&logoColor=A6CE39" alt="ORCID" />
</a>

</div>

## ~/sobre

DevOps e estudante de Engenharia de Computação na UFRN. Hoje, na Aiyra Engenharia de Dados, cuido dos ambientes de desenvolvimento, teste e produção com infraestrutura como código, das pipelines de CI/CD e do monitoramento das aplicações.

Antes disso, fui responsável pela infraestrutura da inPACTA, a incubadora de empresas da ECT/UFRN, que sustenta MVPs de startups e ambientes de pesquisa usados por professores e alunos. Estruturei um cluster Proxmox VE de cinco nós com ZFS e containers LXC, trazendo para dentro dele servidores que antes rodavam isolados, entre eles um com GPU NVIDIA dedicada à pesquisa, cujo passthrough precisou ser preservado sem derrubar o trabalho de quem usava. Para parar de configurar ambiente na mão, criei um template Debian com Docker, agente de monitoramento e limites de log já prontos: um ambiente novo passou a sair de um único clone, já monitorado.

Implantei o Zabbix 7.0 LTS com Grafana por cima, num dashboard único com todos os nós lado a lado e alertas por e-mail. Foi por ele que apareceram problemas que ainda não davam sinal, como um container de produção perto de lotar o disco e o ZFS consumindo memória sem limite. Também entraram cofre de senhas com Vaultwarden, acompanhamento de disponibilidade com Uptime Kuma, acesso às aplicações pelo Nginx Proxy Manager com certificados automáticos, backups no Proxmox Backup Server e deploy dos MVPs por pipelines de CI/CD no GitLab. A parte menos visível foi revisar os acessos servidor por servidor, conferindo chaves SSH, credenciais e permissões, e migrando as senhas para o cofre.

Cheguei na infraestrutura vindo do desenvolvimento, e esse é meu diferencial: foram dois anos como desenvolvedor na Logap, com Angular no front, Django e Spring Boot no back, integração de serviços com GraphQL, gRPC e RabbitMQ, e sustentação de sistemas em produção de clientes do setor público. Por isso entendo o que a aplicação precisa da infraestrutura e consigo investigar problemas que passam pelas duas camadas ao mesmo tempo. Em paralelo, foram quatro anos de Iniciação Científica do CNPq em IA aplicada à educação, com um bot educacional no Discord, uma plataforma integrada ao SIGAA e três artigos publicados.

## ~/stack

<div align="center">

**Infraestrutura e DevOps**

<img src="https://skillicons.dev/icons?i=linux,debian,docker,gitlab,git,grafana,nginx,gcp&theme=dark" alt="Linux, Debian, Docker, GitLab, Git, Grafana, Nginx, Google Cloud" />

<img src="./assets/icons-infra.svg" alt="Proxmox VE, OpenZFS, LXC, Zabbix, Nginx Proxy Manager, Uptime Kuma, Vaultwarden" />

**Backend e Dados**

<img src="https://skillicons.dev/icons?i=py,django,fastapi,java,spring,postgres,redis,rabbitmq,graphql&theme=dark" alt="Python, Django, FastAPI, Java, Spring Boot, PostgreSQL, Redis, RabbitMQ, GraphQL" />

<img src="./assets/icons-backend.svg" alt="gRPC" />

**Frontend**

<img src="https://skillicons.dev/icons?i=angular,ts,react&theme=dark" alt="Angular, TypeScript, React" />

</div>

## ~/projetos

| Projeto | O que é | Stack |
|---|---|---|
| [assistentes-educacionais-com-ia](https://github.com/LucasSpinola/assistentes-educacionais-com-ia) | Trilha aberta, do zero ao avançado, para construir assistentes educacionais: PLN, Transformers, LLMs, RAG e agentes | Python, Jupyter |
| [enem-llm-benchmark](https://github.com/LucasSpinola/enem-llm-benchmark) | Benchmark de LLMs gratuitos nas questões do ENEM, com acurácia por área e intervalos de confiança | Python, Gemini, Groq, OpenRouter |
| [MonitorBot-API](https://github.com/LucasSpinola/MonitorBot-API) | API de PLN que apoia o bot educacional durante as aulas | FastAPI, spaCy |
| [BotDiscord-Educacional](https://github.com/LucasSpinola/BotDiscord-Educacional) | Bot que ajuda professor e alunos de LOP com perguntas, quizzes e informações da turma | Python, discord.py |
| [Web-application](https://github.com/LucasSpinola/Web-application) | Aplicação web de loja de carros | Django |
| [task-hero-auto](https://github.com/LucasSpinola/task-hero-auto) | Automação de tarefas repetitivas de um jogo no Windows | Python |

<img src="./assets/contato.svg" width="100%" alt="Terminal com o contato de Lucas Spinola: lucasspinola3@gmail.com, linkedin.com/in/lucasspinola3, Lattes e ORCID" />
