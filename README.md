<h3 align="center">Previsão do Tempo (API: Open Weather) com Angular e TypeScript</h3>

<h4 align="center">Comandos</h4>

***Instalação do Angular:***
```
npm install -g @angular/cli
```

***Verificando as versões:***
```
node -v
```
```
ng version
```

***Criando o projeto:***
```
ng new weather
```

***Criando as páginas:***
```
ng g m pages/home
```
```
ng g m pages/bookmarks
```

***Criando os componentes:***
```
ng g c pages/home --type page
```
```
ng g c pages/bookmarks --type page
```

***Configurando a chave da API:***

Crie a sua chave em [OpenWeather - Keys](https://home.openweathermap.org/api_keys) e informe no campo `apiKey` dos arquivos abaixo. O campo vem vazio e, sem a chave, a previsão não é carregada. Não faça commit da sua chave.
```
src/environments/environment.ts
```
```
src/environments/environment.prod.ts
```

***Iniciando o Projeto:***
```
ng s
```
```
http://localhost:4200/
```

***Desativar Warning:***
```
ng config -g cli.warnings.versionMismatch false
```

***NGRX: Store***
```
ng add @ngrx/store
```
```
ng add @ngrx/store-devtools
```

***NGRX: Effect***
```
ng add @ngrx/effects
```

***Criando os componentes***
```
ng g c pages/home/components/current-weather
```
```
ng g c /shared/components/detailed-weather
```

<h3 align="center">Links</h3>

[API: OpenWeather - Keys](https://home.openweathermap.org/api_keys) <br>
[jv-weather](https://github.com/JGhignatti/jv-weather) <br>
[NGRX](https://ngrx.io/) <br>
[NGRX: Store](ngrx.io/guide/store) <br>
[Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=pt-BR)
