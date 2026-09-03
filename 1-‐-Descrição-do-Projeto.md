## Tema do Sistema: Gerenciador/Encurtador de URL

#### Vídeo de Apresentação: *[Entrega 1: Tema, descrição e requisitos técnicos](https://youtu.be/SE1fN_wbryQ)*

---

## Descrição: 

O MyLink+ é um sistema web de gerenciamento de links voltado para usuários que necessitam organizar grandes volumes de URLs de forma eficiente. Ele foi idealizado para resolver o problema comum de desorganização ao utilizar a função de favoritos dos navegadores, especialmente em dispositivos móveis.

Este tema se mostra relevante a partir da necessidade pessoal de organizar links de pesquisa, onde os métodos convencionais se mostraram limitados e pouco eficientes, principalmente ao lidar com grande quantidade de conteúdos.

---

## Impacto Esperado

Com a implementação da aplicação, espera-se facilitar a organização e o acesso aos links utilizados em atividades acadêmicas e profissionais. A aplicação permitirá salvar, categorizar e encontrar conteúdos com mais facilidade, além de simplificar o compartilhamento por meio de URLs encurtadas e QR Codes.

Dessa forma, espera-se melhorar a organização, produtividade e eficiência no acesso à informação digital.

---

## Requisitos Funcionais

**RF01 — Gerenciamento de Pastas:**  O sistema deverá permitir ao usuário criar, editar e excluir pastas para organizar as URLs armazenadas.

**RF02 — Gerenciamento de Subpastas:**  O sistema deverá permitir ao usuário criar, editar e excluir subpastas dentro de pastas existentes, possibilitando uma organização hierárquica das URLs.

**RF03 — Gerenciamento de Tags (Categorias):** O sistema deverá permitir ao usuário criar, editar e excluir tags e associá-las às URLs armazenadas, facilitando sua categorização.

**RF04 — Encurtamento de URLs:** O sistema deverá permitir ao usuário encurtar URLs longas, gerando uma URL curta correspondente.

**RF05 — Redirecionamento de URLs:** O sistema deverá redirecionar o usuário para a URL original ao acessar uma URL encurtada válida e armazenada no sistema.

**RF06 — Nomeação de URLs:** O sistema deverá permitir ao usuário atribuir, editar e alterar títulos personalizados para as URLs armazenadas, facilitando sua identificação.

**RF07 — Geração de QR Code:** O sistema deverá permitir ao usuário gerar um QR Code correspondente a uma URL armazenada ou encurtada.

**RF08 — Cadastro de Usuário:** O sistema deve permitir que novos usuários se cadastrem informando nome, e-mail e senha.

**RF09 — Autenticação de Usuário:** O sistema deve permitir que o usuário realize login via e-mail e senha para acessar suas pastas, tags e links salvos.

---

## Requisitos não Funcionais

**RNF01 —**  O sistema deve suportar (inicialmente) 10 milhões de URLs geradas por dia.

**RNF02 —**  As URLs encurtadas geradas pelo sistema devem possuir um código identificador único composto por exatamente 7 caracteres alfanuméricos (base62).

**RNF03 —**  Somente número de (0-9) e caracteres (a-z, A-Z) são permitidos na URL.

**RNF04 —** O banco de dados deve ser otimizado para a proporção estimada de 10 operações de leitura para cada 1 operação de escrita.

**RNF05 —**  O comprimento médio das URLs armazenadas é de 100 bytes.

**RNF06 —**  URLs devem ser armazenadas por um período mínimo de 5 anos.

**RNF07 —**  O sistema deve operar em modo de alta disponibilidade (24/7).

**RNF08 —**  O sistema deve ser uma aplicação web.

---

## Requisitos Técnicos

O desenvolvimento do MyLink+ será realizado com as seguintes tecnologias:

**RT01 — Cassandra (NoSQL):** utilizado para o armazenamento de URLs, garantindo alta disponibilidade e escalabilidade;

**RT02 — PostgreSQL (relacional):** responsável pelo armazenamento dos dados dos usuários;

**RT03 — Bootstrap:** utilizado na construção da interface e padronização visual da aplicação;

**RT04 — Docker:** empregado na conteinerização e gerenciamento dos serviços da aplicação;

**RT05 — PHP:** linguagem principal de desenvolvimento, conforme definido pela ementa da disciplina.


## Navegação

← [Home](https://github.com/estudantegomes/mylinkplus/wiki)