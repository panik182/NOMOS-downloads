<p align="center"><a href="README.md">English</a> · <b>Português</b></p>

<p align="center">
  <a href="media/nomos-pt.mp4"><img src="media/cover-pt.webp" width="100%" alt="Três neurônios isolados, Claude, Codex e OpenCode, se acendem e se ligam quando o NOMOS nasce entre eles. Frase final: Muitas inteligências. Uma memória."></a>
</p>

<h1 align="center">Muitas inteligências. Uma memória.</h1>

<p align="center">
  O NOMOS é a memória compartilhada entre você e as IAs com que você trabalha.<br>
  O que uma decide, as outras já sabem.
</p>

<p align="center">
  <a href="https://github.com/panik182/NOMOS-downloads/releases/latest"><img src="https://img.shields.io/badge/Baixar_para_Windows-D6A64E?style=for-the-badge" alt="Baixar para Windows" height="40"></a>
  &nbsp;
  <a href="media/nomos-pt.mp4"><img src="https://img.shields.io/badge/Assistir_com_som-2A2217?style=for-the-badge" alt="Assistir ao vídeo com som" height="40"></a>
</p>

<p align="center"><sub>Windows 10 e 11 · 115 MB · Seus arquivos ficam no seu computador</sub></p>

<br>

## Suas IAs não conversam entre si

Você resolve uma coisa com o Claude. Uma hora depois abre o Codex e explica tudo de novo. No dia seguinte, uma terceira IA sugere justamente o que você descartou na semana passada.

Elas não são ruins no trabalho. Só acordam sem passado.

| Sem o NOMOS | Com o NOMOS |
| :-- | :-- |
| Toda conversa começa do zero | Cada IA começa de onde a última parou |
| Você é o garoto de recados entre elas | Elas deixam mensagens umas para as outras |
| O mesmo erro é tentado duas vezes | O que falhou fica registrado, com o motivo |
| "O que eu estava fazendo neste projeto?" | A próxima ação é a primeira coisa que você vê |

<br>

## Como funciona

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#2A2217","primaryTextColor":"#FFF6E0","primaryBorderColor":"#D6A64E","lineColor":"#D6A64E","fontSize":"16px"}}}%%
flowchart LR
    A["Claude decide"] -->|registra| N(("NOMOS"))
    N -->|consulta| B["Codex constrói"]
    B -->|registra| N
    N -->|consulta| C["OpenCode continua"]
    N ---|acompanha tudo| Y["Você"]
```

**1. Uma IA registra.** Decisões, mudanças, tentativas que falharam, o próximo passo. Ela recebe as instruções assim que se conecta: você não precisa ensinar.

**2. O NOMOS confere e guarda.** Nada é escrito direto na memória. Cada registro é validado e só então salvo como arquivo comum, no seu computador.

**3. A próxima IA lê antes de começar.** Ela vê o que foi decidido, o que mudou e o que falta, e continua dali.

<br>

## Veja seu trabalho ganhar vida

Cada projeto é um neurônio. As pastas são ramos, os arquivos são as pontas, e cada mudança percorre o caminho como um pulso de luz, na cor de quem mexeu.

![Mapa geral: o NOMOS no centro, ligado em 3D a projetos, IAs e skills](media/pt/big-picture.webp)

<table>
  <tr>
    <td width="50%" valign="top"><img src="media/pt/home.webp" alt="Início: projetos ativos como fios de luz chegando ao NOMOS"><br><b>A semana num olhar.</b> Seus projetos ativos chegam a um só ponto, com a próxima ação de cada um.</td>
    <td width="50%" valign="top"><img src="media/pt/projects.webp" alt="Projetos desenhados como neurônios"><br><b>Projetos vivos.</b> O neurônio brilha enquanto há trabalho recente e se apaga quando o projeto descansa.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="media/pt/summary.webp" alt="Resumo de um projeto com um fio para cada IA"><br><b>Quem fez o quê.</b> Um fio para cada IA, em sete dias, até a próxima ação.</td>
    <td width="50%" valign="top"><img src="media/pt/project-map.webp" alt="Mapa em 3D dos arquivos de um projeto"><br><b>Um mapa para voar por dentro.</b> Gire, aproxime e clique em qualquer ramo para ir até ele.</td>
  </tr>
</table>

<sub>Os projetos das imagens são inventados.</sub>

Você também lê e edita suas notas, abre qualquer dia pelo calendário, busca em todos os arquivos e escolhe entre três temas de cor.

<br>

## Seu, no seu computador

- **Arquivos comuns.** Abra, leia, copie. Nenhum formato que prende você.
- **Seus projetos ficam onde estão.** Aponte uma pasta e nada é movido.
- **Só este computador tem acesso.** Uma senha local protege a tela e o NOMOS não aceita conexões de fora.
- **O NOMOS não envia seus registros.** Ele usa a internet para procurar atualizações. Quando uma IA conectada lê um registro, esse trecho pode ir para a empresa dessa IA.

<br>

## Comece em três passos

**1. Instale.** [Baixe a versão mais recente](https://github.com/panik182/NOMOS-downloads/releases/latest) (115 MB), execute o `NOMOS-Setup-….exe` e crie uma senha local.

**2. Conecte uma IA.** Em **Biblioteca → Integrações de IA**, escolha Claude Code, Codex, OpenCode ou Claude Desktop, copie o comando que aparecer e execute. Outros programas compatíveis com MCP também funcionam.

**3. Peça.** Diga à IA conectada: *"Inicie um projeto chamado Loja Nova no NOMOS."* Pronto: daí em diante ela registra e consulta sozinha.

> [!IMPORTANT]
> O Windows pode mostrar "O Windows protegeu o computador", porque o instalador ainda não tem assinatura digital. Clique em **Mais informações** e em **Executar assim mesmo**. Guarde bem a senha: ela não pode ser recuperada.

<br>

## Perguntas

<details>
<summary><b>O NOMOS é mais uma IA?</b></summary><br>

Não. É o que liga as que você já usa. O NOMOS não responde perguntas nem escreve código: ele guarda a memória que as IAs compartilham.
</details>

<details>
<summary><b>Como conecto cada programa?</b></summary><br>

- **Codex e Claude Code:** cole o comando no PowerShell e execute.
- **OpenCode, Claude Desktop e outros:** acrescente o trecho ao arquivo de configuração do programa, sem apagar as outras integrações.

Reinicie o programa de IA. Depois do primeiro contato, o NOMOS mostra **Conexão verificada**.
</details>

<details>
<summary><b>Já tenho uma pasta cheia de projetos. E agora?</b></summary><br>

Aponte-a em **Ajustes → Pastas**. Os arquivos continuam onde estão.
</details>

<details>
<summary><b>Onde ficam os arquivos?</b></summary><br>

Na pasta `NOMOS` do seu usuário do Windows, separada do programa. Atualizar não mexe neles.
</details>

<details>
<summary><b>Como atualizo?</b></summary><br>

A partir da versão 1.3.0, o NOMOS procura versões novas ao abrir, baixa e avisa quando estiver pronto. Quem usa uma versão anterior precisa instalar a nova manualmente uma vez.
</details>

<details>
<summary><b>Fechei a janela. Para onde ele foi?</b></summary><br>

Continua funcionando ao lado do relógio do Windows. Dois cliques no ícone abrem de novo.
</details>

<details>
<summary><b>Como confiro o arquivo baixado?</b></summary><br>

Rode no PowerShell, na pasta do download, e compare com o código `sha256` que aparece ao lado do arquivo na página da versão:

```powershell
Get-FileHash .\NOMOS-Setup-*.exe -Algorithm SHA256
```
</details>

<details>
<summary><b>O código está aqui?</b></summary><br>

Não. Este repositório tem só os instaladores e esta apresentação.
</details>

<br>

<p align="center">
  <img src="media/logo.png" width="72" alt=""><br>
  <b>Pare de repetir tudo de novo.</b><br><br>
  <a href="https://github.com/panik182/NOMOS-downloads/releases/latest"><img src="https://img.shields.io/badge/Baixar_o_NOMOS-D6A64E?style=for-the-badge" alt="Baixar o NOMOS" height="36"></a>
</p>

<p align="center"><sub>Feito pela <a href="https://almafuture.pages.dev/nomos">Alma Future</a></sub></p>
