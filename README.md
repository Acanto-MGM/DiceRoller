# Sorteador de Dados RPG

Aplicação web para rolagem de dados usada em mesas de RPG. A página permite escolher dados comuns de RPG, rolar várias peças de uma vez, aplicar modificadores e compartilhar o histórico das jogadas em tempo real.

## Funcionalidades

- Dados disponíveis: d4, d6, d8, d10, d12, d20 e d100.
- Rolagem de 1 a 20 dados por vez.
- Modificadores positivos e negativos.
- Destaque visual para crítico natural e falha natural no d20.
- Animação e efeito sonoro durante as rolagens.
- Controle para ativar ou silenciar o som.
- Histórico compartilhado da mesa em tempo real.
- Histórico limitado aos últimos 30 registros.
- Limpeza do histórico compartilhado com confirmação.
- Nome do jogador salvo no navegador.
- Temas claro e escuro, com suporte à preferência do sistema.
- Design responsivo para celulares e computadores.

## Tecnologias

- HTML5
- CSS3
- JavaScript ES Modules
- Web Crypto API (`crypto.getRandomValues`)
- Firebase Realtime Database
- Firebase App Check com reCAPTCHA Enterprise
- Web Audio API

## Como executar

O projeto não possui processo de instalação ou compilação.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Acanto-MGM/diceroller.git
   cd diceroller
   ```

2. Abra o arquivo `index.html` diretamente no navegador ou execute um servidor local:

   ```bash
   python -m http.server 8000
   ```

3. Acesse `http://localhost:8000`.

Para que o histórico funcione, será necessário acesso à internet e configuração válida do Firebase.

## Configuração do Firebase

As configurações do Firebase estão no início do bloco JavaScript em `index.html`.

Para usar o seu próprio projeto:

1. Crie um projeto no [Firebase Console](https://console.firebase.google.com/).
2. Adicione um aplicativo web ao projeto.
3. Ative o Realtime Database.
4. Substitua o objeto `firebaseConfig` em `index.html` pelas credenciais fornecidas pelo Firebase.
5. Configure o App Check no Firebase Console e cadastre o domínio do projeto como um provedor reCAPTCHA Enterprise.
6. Substitua a chave do reCAPTCHA Enterprise no `ReCaptchaEnterpriseProvider` em `index.html`.
7. Configure as regras de segurança do Realtime Database conforme o uso previsto.

O projeto já possui inicialização do Firebase App Check com atualização automática dos tokens:

```javascript
initializeAppCheck(app, {
  provider: new ReCaptchaEnterpriseProvider("SUA_CHAVE_RECAPTCHA_ENTERPRISE"),
  isTokenAutoRefreshEnabled: true
});
```

As rolagens são armazenadas no nó `rolagens` com os seguintes dados:

```json
{
  "jogador": "Nome do jogador",
  "label": "1d20+5",
  "total": 18,
  "rolls": [13],
  "criado": 1700000000000
}
```

## Hospedagem no GitHub Pages

Como o projeto é uma página estática, pode ser publicado pelo GitHub Pages:

1. Acesse **Settings** > **Pages** no repositório.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`.
4. Salve e aguarde a publicação.

## Estrutura do projeto

```text
diceroller/
└── index.html
```

Toda a interface, os estilos e a lógica da aplicação estão reunidos em um único arquivo.

## Segurança

Não use valores de configuração ou credenciais reais em um repositório público sem aplicar as regras de segurança adequadas no Firebase.

Para um projeto compartilhado em público, configure o Realtime Database com regras que permitam apenas os níveis de leitura e escrita necessários.
