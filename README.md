<p align="center"><img src="imagens/logo.png" width="96" alt=""></p>
<h1 align="center">NOMOS</h1>
<p align="center">A memória compartilhada entre você e as IAs com que você trabalha.</p>
<p align="center"><a href="https://github.com/panik182/NOMOS-downloads/releases/latest"><b>Baixar para Windows</b></a></p>

![Início do NOMOS, com os últimos projetos ativos numa linha do tempo](imagens/inicio.webp)

Cada IA começa uma conversa sem saber o que as outras fizeram. O NOMOS resolve isso: Claude, Codex, OpenCode e outras IAs registram ali o que decidiram, o que mudaram e o que falta, e consultam o que já foi feito antes de continuar.

Tudo fica em arquivos comuns, no seu computador, que você pode abrir e ler.

## O que você vê

| | |
| --- | --- |
| **Mapa geral.** O NOMOS no centro, ligado a projetos, IAs, agentes e skills. Dá para girar e entrar em cada ramo. | ![Mapa geral em 3D](imagens/mapa-geral.webp) |
| **Projetos.** Cada projeto é um neurônio, aceso quando há trabalho recente. | ![Galeria de projetos](imagens/projetos.webp) |
| **Resumo.** A próxima ação e o que cada IA fez na semana. | ![Resumo de um projeto](imagens/resumo.webp) |
| **Mapa do projeto.** As pastas e os arquivos em 3D, com um pulso a cada mudança. | ![Mapa em 3D de um projeto](imagens/mapa-do-projeto.webp) |

Você também lê e edita as notas do projeto e escolhe entre três temas de cor. Os projetos das imagens são exemplos.

## Instalar

Precisa de Windows 10 ou 11 de 64 bits. O download tem 115 MB.

1. Abra a [versão mais recente](https://github.com/panik182/NOMOS-downloads/releases/latest) e baixe o arquivo `NOMOS-Setup-….exe`.
2. Execute o arquivo. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e em **Executar assim mesmo**. O aviso existe porque o instalador ainda não tem assinatura digital.
3. Escolha a pasta e conclua a instalação.
4. Abra o NOMOS e crie uma senha de pelo menos 8 caracteres. Ela vale só neste computador e **não pode ser recuperada**: guarde-a.

Ao fechar a janela, o NOMOS continua ao lado do relógio do Windows. Dois cliques no ícone abrem de novo.

## Conectar uma IA

1. No NOMOS, abra **Biblioteca → Integrações de IA**.
2. Em **Conectar uma IA**, escolha o seu programa: Codex, Claude Code, OpenCode ou Claude Desktop / outros.
3. Copie o que aparecer:
   - **Codex e Claude Code:** cole o comando no PowerShell e execute.
   - **OpenCode, Claude Desktop e outros:** acrescente o trecho ao arquivo de configuração do programa, sem apagar as outras integrações.
4. Reinicie o programa de IA. Depois do primeiro contato, o NOMOS mostra **Conexão verificada**.

A IA recebe as instruções de uso ao se conectar. Você não precisa explicar como registrar o trabalho.

## Começar um projeto

- **Já tem uma pasta de projetos?** Aponte-a em **Ajustes → Pastas**. Os arquivos continuam onde estão.
- **Projeto novo?** Peça à IA conectada, por exemplo: *"Inicie um projeto chamado Loja Nova no NOMOS."*

## Perguntas comuns

**Meus dados vão para a internet?**
O NOMOS não envia seus registros. Ele usa a internet para procurar atualizações. Mas, quando uma IA conectada consulta um registro, esse trecho pode ir para a empresa dessa IA.

**Onde ficam os arquivos?**
Na pasta `NOMOS` do seu usuário do Windows, separada do programa. Atualizar não mexe neles.

**Como atualizo?**
A partir da versão 1.3.0, o NOMOS procura versões novas ao abrir, baixa e avisa quando estiver pronto. Quem usa uma versão anterior precisa instalar a nova manualmente uma vez.

**Como confiro o arquivo baixado?**
Rode no PowerShell, na pasta do download, e compare com o código `sha256` que aparece ao lado do arquivo na página da versão:

```powershell
Get-FileHash .\NOMOS-Setup-*.exe -Algorithm SHA256
```

**O código está aqui?**
Não. Este repositório tem só os instaladores e esta apresentação.

---

Feito pela [Alma Future](https://almafuture.pages.dev/nomos).
