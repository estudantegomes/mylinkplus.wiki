#### Vídeo de Apresentação: *[Entrega 4.3: Galeria de Imagens (1xN)](https://drive.google.com/file/d/1POms3DT-Hd8m0NcSGAquk7f2Ntpz0BHn/view?usp=sharing)*

- Branch: `feat/galeria-fotos-perfil`.
- PR: **[galeria imagens 1xn](https://github.com/estudantegomes/mylinkplus/pull/8)**.

## Descrição geral e propósito

A galeria permite personalizar o avatar sem mudar a finalidade de organizar links do MyLink+.
Um usuário guarda até dez fotos e escolhe uma como atual. O avatar aparece no canto superior direito da Home,
abre “Meu perfil” e mostra as iniciais quando não existe foto atual.

São aceitos PNG, JPEG/JPG e WebP até 2 MiB, sujeitos aos limites de dimensões e pixels.
As imagens são recortadas ao centro, redimensionadas para até 512 pixels e regravadas como WebP.
O upload de uma imagem seleciona-a como atual sem apagar as anteriores. A exclusão da foto atual volta às iniciais.

## Banco de dados e relacionamento

`users.id` é referenciado por `profile_photos.user_id`:

- `User::profilePhotos()` usa `hasMany(ProfilePhoto::class, 'user_id')`.
- `ProfilePhoto::user()` usa `belongsTo(User::class, 'user_id')`.
- Uma conta pode possuir várias fotos; cada registro de foto possui exatamente um usuário.
- A FK obrigatória usa `ON DELETE RESTRICT`: uma conta com fotos não pode ser excluída.
- O índice único parcial `one_current_profile_photo_per_user` garante no máximo uma foto atual por conta.
- O PostgreSQL guarda metadados; os bytes ficam em volume privado do filesystem.

Uma galeria de usuário inexistente corresponde a `user_id` sem registro em `users`. A FK rejeita essa inserção,
inclusive por SQL direto. Não é necessária uma tabela intermediária para representar a galeria pessoal.

## Fluxos implementados

### Registro

1. O formulário de `/profile` envia `photo` e `csrf_token` por `multipart/form-data`.
2. O middleware exige sessão válida; `ProfileController::upload()` verifica CSRF e usa o usuário autenticado.
3. `ProfileAvatar::validate()` confere erro do PHP, nome, tamanho real, extensão, MIME, dimensões e pixels.
4. `is_uploaded_file()` exige que o arquivo tenha vindo de um upload HTTP.
5. O serviço bloqueia o proprietário na transação e verifica o limite de fotos.
6. GD decodifica os bytes e produz um WebP novo com identificador aleatório.
7. Os metadados são validados em `ProfilePhoto`; o INSERT e a troca da foto atual usam a mesma conexão/transação.
8. Em caso de falha no INSERT, o serviço remove o arquivo processado e reverte a transação.

### Visualização

O controller encontra a imagem por `User::profilePhotos()->findById()`, vinculando ID e proprietário.
Somente então abre o arquivo privado. Responde com `image/webp`, `nosniff` e `Cache-Control: private, no-store`.
Outras contas recebem 404. A rota da imagem não é um caminho público para o volume.

### Seleção

Uma ação POST com CSRF escolhe uma imagem da própria galeria. O serviço verifica a existência do arquivo,
retira a marcação anterior e marca a nova foto na mesma transação. As fotos antigas permanecem na galeria.

### Remoção

A ação DELETE é enviada pelo formulário com `_method=DELETE` e CSRF.
O serviço verifica o proprietário, remove o arquivo e o registro e confirma a transação.
Conserva uma cópia dos bytes durante a operação para restaurar o arquivo se o banco rejeitar o DELETE.
Falhas abruptas de processo ainda exigem reconciliação; PostgreSQL e filesystem não são uma transação distribuída.

## Validações e autorização

- Formatos aceitos: PNG, JPEG/JPG e WebP; SVG, executáveis e conteúdo incompatível são rejeitados.
- Limites: 2.097.152 bytes, até 4096 pixels por lado, até 4 milhões de pixels e até dez fotos por usuário.
- O MIME declarado pelo navegador não decide a aceitação: `finfo`, cabeçalho da imagem e decodificação são conferidos.
- Reencodificação remove o conteúdo original excedente; nomes de armazenamento não são escolhidos pelo cliente.
- Todas as rotas de perfil estão dentro de `auth`; operações de escrita também exigem CSRF.
- Enviar `user_id` adulterado não muda o proprietário, que vem da sessão.
- Ler, selecionar ou excluir foto de outra conta resulta em 404.
- Dados inválidos retornam 422; CSRF inválido retorna 403; visitante é redirecionado ao login com 302.

## Conceitos e referências de livros

As definições abaixo são explicações próprias apoiadas nas referências, sem transcrição literal.

| Conceito | Definição e aplicação | Referência |
| --- | --- | --- |
| Chave estrangeira | Vincula valores de uma tabela a uma chave referenciada. `profile_photos.user_id` referencia `users.id`. | Silberschatz, Korth e Sudarshan, cap. 4 |
| Integridade referencial | Exige a existência do registro referenciado, impedindo vínculos órfãos. | Silberschatz, Korth e Sudarshan, cap. 4 |
| CASCADE, SET NULL, RESTRICT | CASCADE remove dependentes; SET NULL desfaz a referência quando a coluna permite nulos; RESTRICT recusa excluir o pai com dependentes. Escolhemos RESTRICT para preservar arquivos vinculados. | Silberschatz, Korth e Sudarshan, cap. 4; complemento operacional no manual PostgreSQL |
| multipart/form-data | Codifica os campos e o conteúdo dos arquivos em partes separadas na requisição de formulário. | Gourley et al., cap. 15, seção Multipart Form Submissions |
| MIME Type | Identifica a categoria e o subtipo do conteúdo, como `image/png` ou `image/webp`. | Gourley et al., apêndice D |

**Referências bibliográficas**

1. SILBERSCHATZ, A.; KORTH, H. F.; SUDARSHAN, S. *Database System Concepts*. 7. ed. McGraw-Hill, 2019.
   Capítulo 4, integridade referencial e ações referenciais. [Site oficial](https://db-book.com/).
   [Slides oficiais, 4.40–4.42](https://www.db-book.com/slides-dir/PDF-dir/ch4.pdf).
2. GOURLEY, David et al. *HTTP: The Definitive Guide*. O’Reilly Media, 2002.
   Capítulo 15, seção Multipart Form Submissions; apêndice D, MIME Types.
   [Livro e sumário](https://www.oreilly.com/library/view/http-the-definitive/1565925092/).
   [Apêndice D](https://www.oreilly.com/library/view/http-the-definitive/1565925092/apd.html).

Os números 4.40–4.42 são identificadores dos slides, não páginas da edição impressa do livro.

**Documentação técnica complementar**

- [PostgreSQL — Constraints](https://www.postgresql.org/docs/16/ddl-constraints.html).
- [PHP — Uploads via POST](https://www.php.net/manual/pt_BR/features.file-upload.post-method.php).
- [PHP — imagecreatefromstring](https://www.php.net/manual/pt_BR/function.imagecreatefromstring.php).
- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).

## Testes automatizados

| Categoria | Arquivo | Evidências |
| --- | --- | --- |
| Model/relacionamentos | `tests/Unit/Models/ProfilePhotoTest.php` | HasMany, BelongsTo, proprietário inexistente, RESTRICT, uma foto atual, seleção/exclusão, metadados, iniciais e migração repetível |
| Serviço/validações | `tests/Unit/Services/ProfileAvatarTest.php` | Três formatos, tipo disfarçado, SVG, tamanho real, pixels, reencodificação e upload HTTP obrigatório |
| Acesso HTTP | `tests/Integration/Access/ProfileAccessTest.php` | Visitantes, CSRF, isolamento entre contas, upload, conteúdo real, exclusão física, limite e limpeza após falha de INSERT |
| Aceitação/navegador | `tests/Acceptance/profile/ProfileCest.php` | Upload dos três formatos, visualização, seleção, avatar na Home, remoção do filesystem e rejeição de SVG |

Os testes de model seguem a estrutura do framework e utilizam PostgreSQL de testes, mesmo estando na pasta Unit.
Desenvolvimento e testes usam volumes diferentes; a limpeza automatizada exige APP_ENV testing e diretório próprio.

### Resultado verificado durante a preparação

- PHPUnit local com PostgreSQL 16 e PHP 8.3/GD: **112 testes, 543 assertions, aprovados**.
- PHPCS e PHPStan nível 6: **aprovados**.
- `codecept dry-run acceptance`: oito cenários encontrados, quatro deles da galeria. Isso verifica descoberta, não execução no navegador.
- Cenários Selenium/Codeception: escritos, pendentes de execução no Docker; o ambiente de preparação bloqueou a inicialização do Chromium.
- Build Docker e CI no GitHub: preencher a confirmação depois da execução no projeto.

## Uso de Inteligência Artificial

**Ferramenta:** ChatGPT/Codex, para apoio à modelagem, implementação, testes e documentação.

**Finalidades:** adaptar a entrega ao objetivo do MyLink+, representar usuário/fotos como relação 1:N,
implementar autorização, processar imagens, preparar testes e organizar a explicação para o vídeo.

**Exemplos de prompts discutidos, apresentados em forma resumida:**

- “Usar uma bolinha no canto superior direito da Home; clicar nela abre Meu perfil; começar com iniciais.”
- “Retirar SVG dos formatos aceitos.”
- “Seguir os requisitos da entrega para upload, visualização, remoção, validações e relacionamento 1:N.”

**Resultados:** arquivos MVC/serviço, migração, configuração Docker, testes automatizados e roteiro com referências.
As ferramentas PHP, GD, PostgreSQL, PHPUnit, PHPCS e PHPStan foram usadas para verificar o código; não são ferramentas de IA.
O aluno deve conferir a integração no próprio ambiente e demonstrar no vídeo o resultado real de seus testes e CI.


← [6 ‐ CRUD Pastas](https://github.com/estudantegomes/mylinkplus/wiki/6-%E2%80%90-Crud-Pastas) &nbsp;&nbsp;|&nbsp;&nbsp; [Home](https://github.com/estudantegomes/mylinkplus/wiki)