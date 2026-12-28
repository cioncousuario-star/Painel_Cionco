# Painel Cionco

Painel web de chamadas de senha:

- `index.html`: tela pública do painel, com chamada por voz e histórico.
- `guiche.html`: tela pública para chamar ou rechamar uma senha, sem login.

As páginas usam o Realtime Database do projeto Firebase `painel-cionco` nos caminhos `chamadaSenha` e `historicoChamadas`.

## Atenção: acesso público

O guichê não pede usuário nem senha: qualquer pessoa com o endereço pode enviar chamadas. O painel e o histórico também são legíveis publicamente. Não inclua nomes de pacientes, dados pessoais ou informações clínicas. As regras abaixo aceitam chamadas nos formatos esperados e impedem apagar ou alterar entradas antigas do histórico, mas alguém ainda pode enviar chamadas válidas repetidamente.

## Preparar o Firebase

No Firebase Console, abra **Realtime Database → Regras** e substitua as regras pelas abaixo:

```json
{
  "rules": {
    "chamadaSenha": {
      ".read": true,
      ".write": "newData.exists()",
      ".validate": "newData.hasChildren(['senha', 'tipo', 'guiche', 'repetir', 'ts']) && newData.child('senha').isString() && newData.child('senha').val().matches(/^[0-9]{1,8}$/) && newData.child('tipo').isString() && (newData.child('tipo').val() === 'Agendar' || newData.child('tipo').val() === 'Agendados' || newData.child('tipo').val() === 'Preferencial') && newData.child('guiche').isString() && newData.child('guiche').val().length > 0 && newData.child('guiche').val().length <= 20 && newData.child('repetir').isBoolean() && newData.child('ts').isNumber()"
    },
    "historicoChamadas": {
      ".read": true,
      "$id": {
        ".write": "!data.exists() && newData.exists()",
        ".validate": "newData.hasChildren(['senha', 'tipo', 'guiche', 'repetir', 'ts']) && newData.child('senha').isString() && newData.child('senha').val().matches(/^[0-9]{1,8}$/) && newData.child('tipo').isString() && (newData.child('tipo').val() === 'Agendar' || newData.child('tipo').val() === 'Agendados' || newData.child('tipo').val() === 'Preferencial') && newData.child('guiche').isString() && newData.child('guiche').val().length > 0 && newData.child('guiche').val().length <= 20 && newData.child('repetir').isBoolean() && newData.child('ts').isNumber()"
      }
    }
  }
}
```

Essas regras não autenticam nem identificam quem chamou. Se futuramente precisar restringir o guichê, será necessário adicionar autenticação ou um serviço seguro no servidor.

## Publicar na Vercel

1. Importe este repositório na Vercel e mantenha as configurações padrão para um site estático.
2. Após publicar, o endereço principal abre `index.html`.
3. Para operar o guichê, abra `https://SEU-ENDERECO.vercel.app/guiche.html`.
4. Os logos `logo-radiologia.png` e `logo-hcpa.png` ficam na raiz do repositório; o título exibido é **CIONCO**.

O Firebase Web config identifica o projeto; as permissões públicas são controladas pelas regras do Realtime Database acima.
