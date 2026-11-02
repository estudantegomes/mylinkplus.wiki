#### Vídeo de Apresentação: *[Entrega 4.2: CRUD de Pastas](sem link)*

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

## Navegação

← [5 ‐ Autenticação](//) &nbsp;&nbsp;|&nbsp;&nbsp; [Home](https://github.com/estudantegomes/mylinkplus/wiki)