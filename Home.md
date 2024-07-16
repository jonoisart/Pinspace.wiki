# Welcome to the Pinspace wiki!

### to run in dev:
1. clone repo
1. from root: `pipenv shell`
1. in shell: 'flask run`

### in another terminal:
 /frontend ->
```shell
npm run build
<C-c>
npm run dev
```

### to reset the db:
1. delete instance and migration folders
1. in shell:
```shell
flask db init
flask db migrate -m 'init migrate'
flask db upgrade
flask seed all <- note it's not "db seed all"
flask run