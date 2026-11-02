#### Vídeo de Apresentação: *[Entrega 4.2: CRUD de Pastas](https://drive.google.com/file/d/17tzxKHgGaZ_Gnz2iIwkWgSXUj9pLwvK8/view?usp=sharing)*

## Descrição: 
- Implementação de pastas e subpastas estruturadas em hierarquia (estilo Google Drive).
- Listagem dinâmica por nível com suporte a Breadcrumb (trilha de navegação).
- Atualização de nome e cor das pastas utilizando requisições assíncronas (PUT/Fetch).
- Exclusão de pastas com confirmação dinâmica via interface.

---

## PR da entrega: [Pull Request](https://github.com/estudantegomes/mylinkplus/pull/6)

--- 

## Autenticação de teste
Para acessar a aplicação e testar as funcionalidades, utilize os scripts de população do banco de dados para criar um usuário comum e um administrador. Execute os seguintes comandos no terminal:

```
./run db:reset  
```
```
./run db:populate
```

## Dados de Login
### Usuário Comum:   
```
usuario@mylink.test 
```
Senha
```
Usuario@123 
```

### Usuário Administrador:   
```
admin@mylink.test 
```
Senha
```
Admin@123 
```
---

## Referências bibliográficas 

- DEWAILLY, Ludovic. Building a RESTful Web Service with Spring. Packt Publishing, 2015. Capítulo 5.
- FOWLER, Martin. Patterns of Enterprise Application Architecture. Addison-Wesley, 2002. Capítulo 14.
- MICROSOFT PATTERNS & PRACTICES. Microsoft Application Architecture Guide. 2. ed. Microsoft Press, 2009. Capítulos 6 e 11; apêndice G.
- DROUYER, Sébastien. FuelPHP Application Development Blueprints. Packt Publishing, 2015. Capítulo 1.
- RICHARDSON, Leonard; RUBY, Sam. RESTful Web Services. O’Reilly Media, 2007. Capítulo 4.
- BEAULIEU, Alan. Learning SQL. 3. ed. O’Reilly Media, 2020. Capítulos 1–3.

## Navegação

← [5 ‐ Autenticação](//) &nbsp;&nbsp;|&nbsp;&nbsp; [Home](https://github.com/estudantegomes/mylinkplus/wiki)