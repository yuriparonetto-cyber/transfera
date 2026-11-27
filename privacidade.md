# Política de privacidade do Transfera

*Última atualização: 26 de novembro de 2026*

O Transfera é um aplicativo de código aberto (licença MIT) para Mac que envia, baixa, sincroniza e confere arquivos entre o seu computador e serviços de armazenamento em nuvem, como Google Drive, OneDrive, Dropbox, Amazon S3 e servidores SFTP, FTP e WebDAV.

## Resumo

- **O Transfera não coleta, não vende e não compartilha nenhum dado seu.** Não temos servidores: o app não manda nada para nós.
- **Seus arquivos vão direto do seu Mac para o provedor que você escolheu** (e do provedor para o seu Mac), sem passar por nenhum servidor intermediário.
- **Seus acessos ficam só no seu Mac,** guardados num arquivo cifrado do próprio app, que só abre neste Mac.

## Quais dados o app acessa e por quê

| Dado | Para quê | Onde fica |
|---|---|---|
| Arquivos e pastas da sua conta na nuvem (lista, nomes, tamanhos, datas, hash/checksum) | Mostrar os seus arquivos, enviar, baixar, sincronizar e conferir se a cópia está completa | Lidos direto do provedor; nada é guardado fora do seu Mac |
| Nome e e-mail da conta conectada, e o espaço usado | Mostrar qual conta está conectada e quanto espaço sobra | No seu Mac (arquivo de configuração do app) |
| Token de acesso OAuth (Google, Microsoft, Dropbox) | Manter você conectado sem pedir a senha toda hora | **Num arquivo cifrado do app** (AES-256), só no seu Mac. Escolhendo "Só desta vez", fica só na memória e some ao fechar o app |
| Senhas e chaves de acesso (S3, SFTP, FTP, WebDAV) | Conectar aos servidores que você mesmo configurou | **Num arquivo cifrado do app** (AES-256), só no seu Mac |
| Fila de transferências, relatórios de conferência e links que você criou | Retomar envios depois de reiniciar e mostrar o histórico | No seu Mac (pasta de dados do app) |

O Transfera **nunca** vê nem guarda a senha da sua conta Google, Microsoft ou Dropbox: o login acontece na página oficial do provedor, no seu navegador.

## Uso dos dados do Google (Google API Services User Data Policy)

O uso e a transferência, para qualquer outro app, das informações recebidas das APIs do Google seguem a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado.

- O Transfera pede o escopo `https://www.googleapis.com/auth/drive` só para fazer o que você pede no app: listar, enviar, baixar, criar pastas, sincronizar, conferir e criar links de compartilhamento.
- Os dados do Google Drive não são usados para publicidade, não são vendidos, não são usados para treinar modelos de IA e não são transferidos a terceiros.
- Nenhuma pessoa lê os seus dados: não existe servidor do Transfera.

## Compartilhamento com terceiros

Nenhum. A única comunicação de rede do app é **entre o seu Mac e o provedor que você conectou** (Google, Microsoft, Dropbox, Amazon etc.), seguindo os termos e a política de privacidade de cada um.

## Como apagar os seus dados

- **Remover uma conta no app** (Conexões → 🗑) apaga o acesso guardado no Mac e, no Google e no Dropbox, também revoga a autorização no provedor.
- Você também pode revogar o acesso a qualquer momento em:
  - Google: <https://myaccount.google.com/permissions>
  - Microsoft: <https://account.live.com/consent/Manage> (pessoal) ou <https://myapps.microsoft.com> (trabalho/escola)
  - Dropbox: <https://www.dropbox.com/account/connected_apps>
- Para apagar tudo o que o app guardou no Mac, apague o app e a pasta `~/Library/Application Support/com.paroneto.transfera`.

## Crianças

O Transfera não é direcionado a menores de 13 anos e não coleta dados de ninguém.

## Mudanças nesta política

Se esta política mudar, a nova versão será publicada nesta mesma página, com a data atualizada.

## Contato

Dúvidas: abra uma issue no repositório do projeto ou escreva para o contato indicado na página do Transfera.

---

# Transfera Privacy Policy (English)

*Last updated: November 26, 2026*

Transfera is an open-source (MIT) Mac app that uploads, downloads, syncs and verifies files between your computer and cloud storage services such as Google Drive, OneDrive, Dropbox, Amazon S3, and SFTP, FTP and WebDAV servers.

**Summary**
- **Transfera does not collect, sell or share any of your data.** We run no servers; the app sends nothing to us.
- **Your files go straight from your Mac to the provider you chose** (and back), with no intermediary server.
- **Your access tokens, passwords and keys stay on your Mac,** stored in an encrypted file (AES-256) that only opens on this Mac. If you choose "Just this time", they stay only in memory and disappear when the app quits.

**Google user data.** Transfera's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. The `drive` scope is used only to perform the actions you request in the app (list, upload, download, create folders, sync, verify and create share links). Google Drive data is never used for advertising, never sold, never used to train AI models and never transferred to third parties.

**Third parties.** None. The app only talks to the providers you connect, under their own terms and privacy policies.

**Deleting your data.** Removing an account in the app deletes its stored credentials and, for Google and Dropbox, revokes the authorization. You can also revoke access at any time in your Google, Microsoft or Dropbox account settings, and delete `~/Library/Application Support/com.paroneto.transfera` to remove everything the app stored locally.

**Changes.** Any update will be published on this page with a new date.

**Contact.** Open an issue in the project's repository or use the contact listed on the Transfera page.
