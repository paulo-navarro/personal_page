# personal_page

Página pessoal (paulonavarro.com). Vue (vue-cli) servido por nginx em produção.

```bash
./menu dev        # servidor de desenvolvimento em http://localhost:8080 (container node)
./menu prod       # build da imagem de produção e sobe o nginx na 8080
./menu down       # derruba os containers
```

O código fica em `app/`. O deploy é feito pelo workspace: `./menu deploy home`.
