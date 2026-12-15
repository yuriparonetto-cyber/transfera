# Política de privacidade do Transfera

🇺🇸 *English version: [Transfera privacy policy](https://usetransfera.app/en/privacy)*

*Última atualização: 1º de dezembro de 2026*

O Transfera é um aplicativo gratuito para Mac que envia, baixa, sincroniza e confere arquivos entre o seu computador e serviços de armazenamento em nuvem, como Google Drive, OneDrive, Dropbox, Amazon S3 e servidores SFTP, FTP e WebDAV.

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

## Downloads da internet (aba Downloads)

Quando você cola um link na aba Downloads (ou manda pela extensão do navegador), o Transfera baixa **direto do site desse link** para o seu Mac:

- **Arquivos e vídeos:** o app conversa só com o site do link (e, para vídeos, usa as ferramentas yt-dlp e ffmpeg instaladas no seu Mac para ler a página e converter para MP4, MP3 ou WAV).
- **Torrents (magnet e .torrent):** para baixar, o app se conecta a outros usuários da rede BitTorrent. Como em qualquer programa de torrent, **o seu endereço IP fica visível para eles** enquanto o download acontece. Ao terminar, o Transfera para de compartilhar.
- Nada disso passa por servidores do Transfera, e o app não guarda histórico do que você baixou além da lista na própria tela (que some ao fechar o app).

## Extensão do navegador

A extensão do Transfera (Chrome, Brave, Edge, Arc) existe só para mandar downloads, vídeos e links de torrent do navegador para o app no seu Mac.

- **O que ela lê:** o endereço do download ou da página que você pede para baixar (com o nome e o tamanho do arquivo, quando o navegador sabe); os **cookies do site desse download**, para o app conseguir baixar arquivos que exigem a sua conta no site; e os endereços dos vídeos e áudios que a página carregou, para listar no menu da extensão.
- **Para onde vai:** só para o app Transfera no seu próprio computador, pela comunicação local entre o navegador e o app ("native messaging"). Os cookies existem só enquanto o download acontece (na memória ou num arquivo temporário do app, apagado assim que o download termina).
- **O que ela não faz:** não tem anúncios nem análise de uso, não manda nada para servidores, não vende nem compartilha dados e não carrega código de fora.
- **O que fica guardado no navegador:** só se a captura de downloads está ligada e, enquanto a aba está aberta, a lista de vídeos que ela carregou. Remover a extensão apaga tudo.

## Uso dos dados do Google (Google API Services User Data Policy)

O uso e a transferência, para qualquer outro app, das informações recebidas das APIs do Google seguem a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado.

- O Transfera pede o escopo `https://www.googleapis.com/auth/drive` só para fazer o que você pede no app: listar, enviar, baixar, criar pastas, sincronizar, conferir e criar links de compartilhamento.
- Os dados do Google Drive não são usados para publicidade, não são vendidos, não são usados para treinar modelos de IA e não são transferidos a terceiros.
- Nenhuma pessoa lê os seus dados: não existe servidor do Transfera.

## Compartilhamento com terceiros

Nenhum dado seu é vendido ou compartilhado. O app só se comunica com quem você escolhe: **o provedor que você conectou** (Google, Microsoft, Dropbox, Amazon etc.), seguindo os termos e a política de privacidade de cada um; **o site de um link que você pediu para baixar**; e, nos torrents, **os outros usuários da rede BitTorrent** que têm o arquivo.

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

*Last updated: December 1, 2026*

Transfera is a free Mac app that uploads, downloads, syncs and verifies files between your computer and cloud storage services such as Google Drive, OneDrive, Dropbox, Amazon S3, and SFTP, FTP and WebDAV servers.

**Summary**
- **Transfera does not collect, sell or share any of your data.** We run no servers; the app sends nothing to us.
- **Your files go straight from your Mac to the provider you chose** (and back), with no intermediary server.
- **Your access tokens, passwords and keys stay on your Mac,** stored in an encrypted file (AES-256) that only opens on this Mac. If you choose "Just this time", they stay only in memory and disappear when the app quits.

**Google user data.** Transfera's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. The `drive` scope is used only to perform the actions you request in the app (list, upload, download, create folders, sync, verify and create share links). Google Drive data is never used for advertising, never sold, never used to train AI models and never transferred to third parties.

**Downloads from the internet.** When you paste a link in the Downloads tab (or send it from the browser extension), Transfera downloads straight from that link's website to your Mac, using yt-dlp and ffmpeg on your Mac for videos (MP4, MP3 or WAV). For torrents (magnet and .torrent) the app connects to other BitTorrent users, so, as with any torrent program, **your IP address is visible to them** while downloading; Transfera stops sharing when the download ends. None of this goes through Transfera servers.

**Browser extension.** The Transfera extension (Chrome, Brave, Edge, Arc) only sends downloads, videos and torrent links from your browser to the app on your Mac. It reads the address of the download or page you ask to download, **that site's cookies** (so the app can fetch files that need your account), and the addresses of videos and audio the page loaded. This goes only to the Transfera app on your computer through local native messaging; cookies exist only while the download runs. No ads, no analytics, no servers, no selling or sharing of data, no remote code. It stores in your browser only whether capture is on and, while a tab is open, its media list; removing the extension deletes it.

**Third parties.** No data is sold or shared. The app only talks to whom you choose: the cloud providers you connect (under their own terms and privacy policies), the website of a link you asked to download, and, for torrents, the other BitTorrent users who have the file.

**Deleting your data.** Removing an account in the app deletes its stored credentials and, for Google and Dropbox, revokes the authorization. You can also revoke access at any time in your Google, Microsoft or Dropbox account settings, and delete `~/Library/Application Support/com.paroneto.transfera` to remove everything the app stored locally.

**Changes.** Any update will be published on this page with a new date.

**Contact.** Open an issue in the project's repository or use the contact listed on the Transfera page.
