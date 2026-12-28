# Painel Cionco

Painel web de chamadas de senha:

- `index.html`: tela pública do painel, com chamada por voz e histórico.
- `guiche.html`: tela de operação para chamar ou rechamar uma senha.

As duas páginas usam o Realtime Database do projeto Firebase `painel-cionco` e mantêm os caminhos `chamadaSenha` e `historicoChamadas`.

## Preparar o Firebase

1. No Firebase Console, abra **Authentication → Sign-in method** e habilite **E-mail/senha**.
2. Em **Authentication → Users**, crie as contas autorizadas para o painel e para os guichês. Não há cadastro público nas páginas.
3. Configure e verifique os e-mails dessas contas.
4. Em **Realtime Database → Regras**, use regras com uma lista explícita de e-mails autorizados. Substitua os dois valores de exemplo abaixo pelos e-mails reais antes de publicar:

   ```json
   {
     "rules": {
       ".read": "auth != null && (auth.token.email === 'EMAIL_DO_PAINEL' || auth.token.email === 'EMAIL_DO_GUICHE')",
       ".write": "auth != null && auth.token.email === 'EMAIL_DO_GUICHE'"
     }
   }
   ```

   O e-mail do painel só pode ler; o e-mail do guichê pode ler e chamar senhas. Para mais operadores, crie as contas no Console e adicione cada e-mail às regras de leitura e gravação. Não use regras que liberem acesso a qualquer pessoa.

## Publicar na Vercel

1. Importe este repositório na Vercel e mantenha as configurações padrão para um site estático.
2. Após publicar, o endereço principal abre `index.html`.
3. Para operar o guichê, abra `https://SEU-ENDERECO.vercel.app/guiche.html`.
4. Os arquivos `logo-radiologia.png` e `logo-hcpa.png` são opcionais; coloque-os na raiz do repositório para exibi-los. O título do painel já está como **CIONCO**.

O Firebase Web config usado nas páginas identifica o projeto; a autorização dos dados é controlada pelo Authentication e pelas regras do Realtime Database acima.
