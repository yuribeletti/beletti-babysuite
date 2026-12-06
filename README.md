# 👶 Beletti BabySuite

App Android gratuito para acompanhar o dia a dia do bebê: sono com previsão de soneca, mamadas, fraldas, ordenha, remédios com alarme, vacinas do calendário do SUS, temperatura, crescimento, desenvolvimento, ruído branco e histórias ilustradas.

**Privado de verdade:** sem anúncios, sem cadastro e sem servidor. Tudo o que você registra fica só nos celulares da família.

📥 **Baixar:** pela [Beletti Store](https://github.com/yuribeletti/beletti-store) ou na aba **Releases**.

---

## 🔄 Sincronizar os celulares da família

### Pelo Wi-Fi (padrão, sem configurar nada além do código)
1. No primeiro celular, abra **Sincronizar** e toque em **Criar código**.
2. No segundo, toque em **Já tenho um código** e digite o mesmo número.
3. Pronto: sempre que os dois estiverem no mesmo Wi-Fi, os registros se juntam sozinhos.

### Pelo GitHub (opcional, sincroniza de qualquer lugar)
Com um repositório **privado** seu no GitHub, os celulares sincronizam por qualquer internet (Wi-Fi ou dados móveis), mesmo longe um do outro. Quando estiverem no mesmo Wi-Fi, a troca direta continua funcionando e é mais rápida.

🔒 **Seus dados continuam seus:** antes de sair do celular, o arquivo é **criptografado** com o código da família (e com a senha extra, se você usar uma). No GitHub fica só um arquivo embaralhado (`babysuite.enc`), que ninguém consegue ler sem o código. O token fica guardado só no celular e não entra nos backups.

---

## 🛠️ Passo a passo: configurar o GitHub

> Leva uns 5 minutos e é feito uma vez só. Dá para fazer pelo navegador do celular.

### 1. Crie uma conta no GitHub
Se ainda não tem, crie em **[github.com/signup](https://github.com/signup)**. É gratuito.

### 2. Crie o repositório privado
1. Acesse **[github.com/new](https://github.com/new)**.
2. Em **Repository name**, digite: `babysuite-dados` (pode ser outro nome).
3. Marque **Private**. ⚠️ Não use repositório público.
4. Toque em **Create repository**. Não precisa adicionar nenhum arquivo.

### 3. Crie o token de acesso (só para esse repositório)
1. Acesse **[github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)**.
   *(Caminho manual: foto do perfil › Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token.)*
2. **Token name:** `BabySuite`.
3. **Expiration:** escolha a validade mais longa disponível e anote a data para renovar.
4. **Repository access:** marque **Only select repositories** e escolha `babysuite-dados`.
5. **Permissions › Repository permissions › Contents:** mude para **Read and write**.
   *(O "Metadata: Read-only" é marcado automaticamente. Não precisa de mais nada.)*
6. Toque em **Generate token** e **copie** o código que começa com `github_pat_…`.
   ⚠️ Ele só aparece uma vez. Não compartilhe com ninguém além da família.

### 4. Configure no app (nos dois celulares)
1. Abra o BabySuite › **Sincronizar** (os dois celulares já precisam ter o mesmo código da família).
2. No quadro **GitHub (opcional)**, toque em **Configurar**.
3. **Repositório:** cole o link (`https://github.com/seu-usuario/babysuite-dados`) ou só `seu-usuario/babysuite-dados`.
4. **Token:** cole o `github_pat_…`.
5. **Senha extra (opcional, recomendada):** uma senha só da família. Use **a mesma** nos dois celulares.
6. Toque em **Salvar e testar**. Aparecendo "Acesso ao repositório OK", está pronto.
7. Repita no outro celular, com o **mesmo** repositório, o mesmo token e a mesma senha extra.

---

## ❓ Dúvidas

**Quando ele sincroniza?** Alguns segundos depois de cada registro, ao abrir o app e no intervalo automático (15 min a 2 h, em Sincronizar).

**E sem internet?** Os registros ficam guardados no celular e sobem quando a conexão voltar.

**Se os dois mudarem a mesma coisa?** Vale a alteração mais recente. Nada feito no outro celular é apagado.

**Troquei de celular.** Instale o app, use o mesmo código da família e configure o GitHub de novo: tudo volta.

**Apareceu "token inválido ou vencido".** Gere um token novo (passo 3) e cole em Sincronizar › GitHub › Alterar.

**Apareceu "outro código da família ou outra senha extra".** Os dois celulares precisam ter o mesmo código e a mesma senha extra.

**Quero parar de usar o GitHub.** Sincronizar › GitHub › Remover. O app volta a sincronizar só pelo Wi-Fi.

---

Criado por **Yuri Beletti** em parceria com **Claude, da Anthropic**.
