# Configuração Inicial para Nova Máquina

## Remover Configurações Anteriores
Caso o projeto já tenha sido gerado um APK por outro usuário, é necessário seguir este passo:

1. Acesse o arquivo `app.json` e apague a seção `"extra": {}` e todo o seu conteúdo.
2. Ainda dentro do `app.json`, altere o nome do slug:
   ```json
   "slug": "adicioneOutroNome"
   ```

## Criar Conta no Expo

1. Acesse o site do Expo: [https://expo.dev/](https://expo.dev/)
2. Crie uma conta (`Sign Up`).

## Instalar `eas-cli`

Dentro da pasta do seu projeto, abra o terminal (`CMD`) e execute:

```sh
npm install -g eas-cli
```

## Login no Expo

No terminal, digite:

```sh
eas login
```

Insira seu login e senha.

Agora já podemos rodar o build do projeto.

## Gerar um Novo APK

Sempre que precisar gerar um novo APK (após qualquer mudança no projeto), execute:

```sh
eas build -p android --profile preview
```

## Atualização de Versão

Caso o projeto precise de uma atualização em alguma feature, é necessário alterar a versão do aplicativo:

- Para alterações pequenas, modifique o último número.
- Para alterações significativas, altere o número do meio.
- Para alterações muito grandes, altere o primeiro número.

### Arquivo `eas.json`

```json
{
  "cli": {
    "version": ">= 6.0.3"
  }
}
```

### Arquivo `app.json`

```json
{
  "expo": {
    "name": "SaudeKids",
    "slug": "SaudeKidsV2",
    "version": "1.0.3"
  }
}
```

