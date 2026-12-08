<p align="center">
  <img src="imagens/icone.png" width="96" alt="Horu">
</p>

<h1 align="center">Horu</h1>

<p align="center">
  <b>O banco de horas das suas habilidades</b>: cada sessão de prática vira saldo, o saldo
  vira nível, e o caminho vai de Iniciante até <i>Takumi</i> 匠, com 60 mil horas.
</p>

<p align="center">
  <a href="README.en.md">English</a> ·
  <a href="ARQUITETURA.md"><b>Arquitetura</b></a> ·
  <a href="https://www.axisforge.com.br"><b>No ar</b></a> (beta fechado) ·
  Projeto pessoal · Código em repositório privado
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="imagens/capa-escura.png">
    <img src="imagens/capa-clara.png" width="100%" alt="O Horu no computador, com o mapa do ano e as horas por semana, e no celular, com o anel do dia">
  </picture>
</p>

<table align="center">
  <tr>
    <td align="center"><b>305</b><br><sub>testes<br>automatizados</sub></td>
    <td align="center"><b>15</b><br><sub>migrations testadas num<br>Postgres de verdade</sub></td>
    <td align="center"><b>805 → 484 kB</b><br><sub>de JavaScript no<br>primeiro carregamento</sub></td>
    <td align="center"><b>PT · EN</b><br><sub>claro e escuro,<br>celular e computador</sub></td>
  </tr>
</table>

## Por que existe

Aplicativo de hábito pergunta se você praticou hoje. Eu queria saber outra coisa: **quanto
já pratiquei na vida**, e ver esse número crescer.

O Horu trata prática como dinheiro no banco. Você escolhe a habilidade, liga o relógio, e o
tempo entra no saldo dela. Perder um dia não apaga nada: dizem que 10 mil horas fazem um
expert, e os *takumi*, os mestres artesãos do Japão, chegam a 60 mil. Numa conta desse
tamanho, o que importa é voltar.

> *Parar um dia não é falhar. O anel espera.*

## O que faz

<p align="center">
  <img src="imagens/pratica.gif" width="250" alt="Uma sessão completa: escolher a skill, 25 minutos em câmera rápida, a pausa e o modo zen">
  &nbsp;
  <img src="imagens/pausa.png" width="250" alt="A pausa entre dois ciclos: levante, alongue, beba água, o anel espera">
  &nbsp;
  <img src="imagens/zen.png" width="250" alt="Modo zen no tema escuro: só o relógio e a skill">
</p>

<p align="center"><sub>Uma sessão em câmera rápida · a pausa entre ciclos · o modo zen, no tema escuro</sub></p>

| | |
|---|---|
| **Prática** | Pomodoro de 15, 25, 45 minutos ou do seu tamanho, com pausas, ou cronômetro livre; o tempo segue contando com a aba em segundo plano |
| **Hoje** | um anel que enche conforme a meta do dia, e a sequência de dias praticados |
| **Skills** | um nível a cada 30 minutos, sub-skills, atributos e o histórico com a origem de cada sessão |
| **Progresso** | mapa do ano, horas por semana, radar de atributos e o total de todas as skills |
| **Roteiro** | uma sequência de blocos que o relógio conduz sozinho (em teste, só para administradores) |
| **Recuperação** | a aba fechou no meio? O tempo já contado pode ser registrado na volta, até de outro aparelho |
| **Importação** | traz horas de uma planilha CSV, com prévia e o motivo de cada linha recusada |
| **Conquistas** | 19 selos, da primeira sessão às 60 mil horas |
| **Do seu jeito** | português e inglês, claro e escuro, instalável no celular como app |

### Cada 30 minutos, um nível

<p align="center">
  <img src="imagens/skills.png" width="100%" alt="Grade de skills no tema escuro: cada cartão tem o anel do nível, as sub-skills, o saldo de horas e quanto falta para subir">
</p>

O anel fecha a cada meia hora e a skill sobe de nível. Quem já chega sabendo alguma coisa
estima a prática anterior ao criar a skill, e não começa do zero.

### Nenhuma hora some

| A aba fechou no meio da sessão | As horas estão numa planilha |
|:---:|:---:|
| <img src="imagens/recuperacao.png" width="360" alt="Cartão de recuperação: você estava praticando Japonês, registrar 42 minutos, lançar horas manualmente ou descartar"> | <img src="imagens/importacao.png" width="440" alt="Prévia da importação de CSV: 6 linhas prontas e 4 ignoradas, cada uma com o motivo"> |
| O que o relógio já tinha contado entra com um toque. O resto, que ninguém conferiu, só por lançamento manual. | A prévia mostra o que entra e por que o resto fica de fora. Importar o mesmo arquivo de novo não duplica nada. |

### Roteiro: a sessão inteira, bloco a bloco

<p align="center">
  <img src="imagens/roteiro-editor.png" width="250" alt="Editor de roteiro: skill, duração, sub-skill e o que fazer quando o bloco zerar">
  &nbsp;
  <img src="imagens/roteiro-tocando.png" width="250" alt="Roteiro em andamento: bloco 2 de 4, com a lista dos próximos">
  &nbsp;
  <img src="imagens/roteiro-resumo.png" width="250" alt="Resumo do roteiro: mais uma hora, dividida por skill e sub-skill">
</p>

Vinte minutos de listening, cinco de descanso, quinze de conversação. A sequência é montada
uma vez e o relógio conduz: ao zerar, cada bloco **pausa**, **segue** para o próximo ou abre
um **descanso**, que não conta como prática. No fim, cada bloco já foi salvo na skill certa.

### Dezenove conquistas, dois temas

<table align="center">
  <tr>
    <td align="center"><img src="imagens/conquistas.png" width="400" alt="Conquistas: 9 de 19 alcançadas"></td>
    <td align="center"><img src="imagens/temas.png" width="480" alt="A tela Hoje dividida na diagonal: metade no tema claro, metade no escuro"></td>
  </tr>
</table>

## Decisões de engenharia

- **O relógio não conta segundos, compara horários.** O navegador freia os timers de uma aba
  escondida, então somar "mais um" a cada segundo atrasa. O Horu guarda quando a sessão
  começou e calcula o resto, e acerta mesmo depois de meia hora em segundo plano.
- **Salvar duas vezes não soma duas vezes.** Cada sessão nasce com uma chave única. Se a rede
  cair e o app reenviar, o banco reconhece a chave e devolve o mesmo recibo.
- **Tempo conferido e tempo alegado não se misturam.** Se a aba fecha, o que o relógio já
  tinha contado pode ser registrado na hora. O que passou com ela fechada ninguém viu, e só
  entra por um lançamento manual, com limites.
- **Regras no banco, não na tela.** Registrar tempo, importar, conquistar e entrar no beta são
  funções no Postgres, que conferem tudo de novo. Cada pessoa só enxerga o que é dela (RLS).
- **Erro de regra não é erro de rede.** Se o banco recusa, o app explica e para. Se a conexão
  caiu, ele guarda o que foi feito e tenta de novo com a mesma chave.
- **O banco faz a conta, a tela só desenha.** As 19 conquistas saem de uma única consulta, que
  vale até para o que foi praticado antes de elas existirem. A sequência e o mapa do ano
  chegam prontos, no fuso de quem usa, sem baixar o histórico inteiro.
- **Carrega só o que vai usar.** Progresso, Perfil e Roteiro vêm sob demanda. Se um pedaço
  falhar ao baixar, só aquela tela avisa, e o relógio continua rodando.
- **Dois idiomas sem buraco.** A frase em português é a própria chave da tradução, e um teste
  falha se alguma ficar sem versão em inglês.

```mermaid
flowchart LR
    subgraph Nav["Navegador"]
        Puro["Lógica pura<br/>relógio · roteiro<br/>recuperação · CSV"]
        Local[("Rascunho<br/>da sessão")]
        UI["Interface<br/>React · TypeScript"]
    end
    subgraph Nuvem["Supabase"]
        Auth["Auth<br/>e-mail · Google"]
        Fn["Funções no banco<br/>regras + chave única"]
        PG[("Postgres<br/>com RLS")]
    end

    Puro <--> UI
    Local <-- "a cada 15 s" --> UI
    UI -. "entrar" .-> Auth
    UI <-- "sessão + chave" --> Fn
    Fn <--> PG
```

➡️ **[Arquitetura em detalhe](ARQUITETURA.md)**: como uma hora entra no banco passo a passo,
a recuperação de sessão, a máquina de estados do Roteiro, as conquistas em SQL, a segurança,
a economia de rede e as renúncias de cada escolha.

## Qualidade

| Camada | Testes | Como é verificada |
|---|:---:|---|
| Lógica pura | 132 | relógio, Roteiro, recuperação, CSV, datas, idiomas e avisos, sem tela e sem rede |
| **Banco** | 115 | as migrations rodam num **Postgres de verdade (PGlite/WASM)**, e os testes tentam burlar as regras: usar recurso de administrador, mexer na foto de outra pessoa, importar a mesma linha duas vezes |
| **Navegador real** | 58 | um navegador controlado por código usa o app como uma pessoa: pratica, recarrega no meio, perde a conexão, troca o idioma, tenta se cadastrar sem vaga |

Cada problema real virou teste. O CSV que o Excel salva no Brasil não vem em UTF-8 e estragava
os acentos. Voltar para a aba recarregava o app inteiro. E toda função nova no Supabase nasce
liberada para visitantes sem login: hoje um teste confere uma por uma.

## Tecnologias

**TypeScript** · React 19 · Vite · Tailwind CSS · Recharts · **PostgreSQL** (PL/pgSQL, RLS) ·
**Supabase** (Auth, Storage, Edge Functions) · Web Push · Web Audio · Vercel ·
node:test · PGlite · Puppeteer

## Status

<p align="center">
  <a href="https://www.axisforge.com.br"><img src="imagens/entrada.png" width="100%" alt="Tela de entrada: 10 mil horas fazem um expert, 60 mil fazem um takumi"></a>
</p>

No ar em **beta fechado** desde dezembro de 2026, com vagas limitadas:
**[www.axisforge.com.br](https://www.axisforge.com.br)**.

Nasceu em fevereiro como SkillForge, um painel pessoal com visual cyberpunk, e foi redesenhado
no fim de outubro, já como Horu. Os lembretes por notificação estão implementados e testados,
mas o envio ainda não foi ligado. Depois deles vêm as integrações, para trazer horas de outros
apps.

## Acesso ao código

O código-fonte fica num **repositório privado**. Se você é recrutador(a) ou está
avaliando meu trabalho, posso liberar acesso de leitura:

1. me mande um e-mail com o assunto **"Acesso ao Horu"**;
2. diga a empresa ou o processo seletivo e o seu **usuário do GitHub**.

Também posso mostrar e conversar sobre o código numa entrevista.

## Contato

**Ares** · [LinkedIn](https://www.linkedin.com/in/aresd-dev) · [aresd.dev@gmail.com](mailto:aresd.dev@gmail.com?subject=Acesso%20ao%20Horu)

<sub>© 2026 Ares. Imagens e texto desta página: todos os direitos reservados. O código-fonte do Horu não é público.
Os dados nas capturas são fictícios.</sub>
