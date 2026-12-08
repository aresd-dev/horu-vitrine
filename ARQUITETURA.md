# Arquitetura do Horu

<sub><a href="README.md">← voltar</a> · <a href="ARCHITECTURE.en.md">English</a></sub>

Como o Horu é construído por dentro: as peças, o caminho de uma hora até o saldo, o que
acontece quando algo dá errado no meio, e as escolhas (e renúncias) por trás de cada decisão.

---

## 1. As peças, e uma regra

```mermaid
flowchart LR
    subgraph Nav["Navegador (celular ou computador)"]
        Puro["Lógica pura<br/>relógio · roteiro<br/>recuperação · CSV"]
        Local[("Rascunho<br/>neste aparelho")]
        UI["Interface<br/>React · TypeScript"]
    end
    subgraph Nuvem["Supabase"]
        Auth["Auth<br/>e-mail · Google"]
        Fn["Funções no banco<br/>regras · chave única"]
        Fotos[("Storage<br/>fotos de perfil")]
        Aviso["Função agendada<br/>lembretes"]
        PG[("Postgres<br/>com RLS")]
    end

    Puro <-- "1 · calcula" --> UI
    Local <-- "2 · a cada 15 s" --> UI
    UI -. "entrar" .-> Auth
    UI <-- "3 · sessão + chave" --> Fn
    UI -. "foto" .-> Fotos
    UI -. "notificação" .- Aviso
    Fn <-- "4 · grava" --> PG
```

**A regra do projeto:** nenhuma hora some e nenhuma hora conta duas vezes. Quase tudo nesta
página existe para cumprir essa frase quando a rede cai, a aba fecha ou dois aparelhos tentam
salvar a mesma sessão.

| Peça | Responsabilidade |
|---|---|
| **Interface (React)** | telas, relógio, sons, temas e idiomas: mostra, pergunta e envia |
| **Lógica pura (TypeScript)** | relógio, Roteiro, recuperação e leitura de CSV, em funções sem tela, sem rede e sem relógio global |
| **Banco (Postgres)** | regras de negócio em funções, permissão linha a linha, conquistas e estatísticas |
| **Supabase** | contas, fotos e a função dos lembretes |
| **Vercel** | hospeda o site; não há servidor próprio |

---

## 2. Os dados

```mermaid
erDiagram
    PESSOA ||--o{ SKILL : "cria"
    SKILL ||--o{ SESSAO : "recebe tempo"
    PESSOA ||--o{ CONQUISTA : "alcança"
    PESSOA ||--o{ ROTEIRO : "monta"
    ROTEIRO ||--|{ BLOCO : "em ordem"
    SKILL ||--o{ BLOCO : "é praticada em"
    PESSOA ||--o| SESSAO_ABERTA : "no máximo uma"
    SKILL {
        texto nome
        lista sub_skills
        lista atributos
        numero saldo_em_minutos
    }
    SESSAO {
        chave unica
        numero duracao
        tipo origem
        numero saldo_antes
        numero saldo_depois
    }
    BLOCO {
        numero duracao
        tipo ao_zerar
        numero descanso
    }
```

- **O saldo é um extrato.** O total da skill fica pronto, para a tela abrir rápido, e cada
  sessão cronometrada guarda o saldo de antes e o de depois. É isso que o recibo mostra.
- **A origem não se perde.** Pomodoro, livre, roteiro, manual ou importada: o histórico diz de
  onde veio cada minuto, e as conquistas de prática só contam o que foi cronometrado.

---

## 3. O relógio

Navegadores economizam bateria freando os timers de abas escondidas. Um relógio que soma "mais
um" a cada segundo atrasa assim que a pessoa troca de aba, que é justamente o uso normal de
um Pomodoro.

O relógio do Horu não conta nada: ele guarda **quando começou** e, a cada olhada, calcula a
diferença. A função que faz isso é pura, recebe o horário de fora, e resolve de uma vez tudo o
que aconteceu desde a última olhada:

```ts
// O estado nunca depende de quantos "ticks" houve, só de quanto tempo passou.
function tick(estado, agora) {
  while (estado.fase === 'rodando') {
    const bloco = estado.blocos[estado.indice];
    const falta = bloco.duracao - (agora - estado.inicio);
    if (falta > 0) return estado;         // ainda contando
    const zerouEm = agora + falta;        // o instante exato, mesmo que já tenha passado
    estado = proximo(estado, zerouEm);    // pausa, segue ou descansa a partir dali
  }
  return estado;
}
```

<sub>Trecho simplificado para ilustrar a ideia.</sub>

Se três blocos zeraram com a aba escondida, a volta encontra os três concluídos, cada um no
instante em que de fato acabou. E, como o horário entra por parâmetro, os testes atravessam
horas de prática em milissegundos.

---

## 4. Uma hora entra no banco

```mermaid
sequenceDiagram
    participant A as App
    participant R as Rascunho local
    participant B as Banco
    A->>A: começou: anota o horário e cria a chave da sessão
    loop a cada 15 s
        A->>R: guarda o tempo contado e a chave
    end
    A->>B: registrar (chave, skill, tempo)
    B->>B: trava a linha da skill
    alt chave nova
        B->>B: soma no saldo e grava a sessão
        B->>B: gatilho recalcula as conquistas
    else chave já usada
        B->>B: não soma nada
    end
    B-->>A: recibo (saldo antes e depois)
    Note over A,B: sem resposta, o app reenvia com a mesma chave
    A->>R: apaga o rascunho
```

- **A chave nasce com a sessão**, não com o clique em salvar. Por isso qualquer caminho
  (salvar, reenviar, recuperar depois, recuperar de outro aparelho) chega ao banco com a mesma
  identidade, e a segunda vez devolve o recibo da primeira.
- **A linha da skill fica travada durante a conta.** Dois aparelhos salvando ao mesmo tempo
  entram em fila em vez de um apagar a soma do outro.
- **Se outro aparelho já registrou a sessão, o app avisa.** Sem isso, o tempo pareceria ter
  sumido, quando na verdade já estava no saldo.
- **Recusa e queda são coisas diferentes.** Uma regra violada não adianta repetir: o app
  explica. Uma falha de rede, sim: o app guarda e tenta de novo.

---

## 5. Quando a sessão é interrompida

Bateria acabou, navegador travou, a aba foi fechada sem querer.

```mermaid
flowchart TD
    A["O app abriu"] --> B{"Há rascunho<br/>neste aparelho?"}
    B -- "sim" --> S["Separa o tempo"]
    B -- "não" --> D{"Há sessão aberta<br/>em outro aparelho?"}
    S -- "com a aba fechada" --> G["Só por lançamento manual,<br/>com limites"]
    S -- "contado pelo relógio" --> E["Registra com um toque<br/>(só pode reduzir)"]
    D -- "sim, parada há 5 min" --> E
    D -- "sim, com sinal recente" --> Y["Não mexe:<br/>ela ainda está viva"]
    D -- "não" --> Z["Segue normal"]
```

O passo que importa é **separar o tempo**. O que o relógio **contou** é confiável e entra
com um toque, no máximo com um ajuste para menos. O tempo com a **aba fechada** ninguém viu: a
pessoa pode ter continuado estudando ou ido almoçar. Esse só entra pelo lançamento manual, que
tem regras próprias.

Os cinco minutos para dar uma sessão como parada também são de propósito. Com a tela apagada o
celular suspende o app, e um limite curto faria uma sessão viva parecer abandonada, pronta para
ser "recuperada" por outro aparelho.

---

## 6. Roteiro: uma máquina de estados

```mermaid
stateDiagram-v2
    direction LR
    state "Concluído" as Fim
    [*] --> Rodando: iniciar
    Rodando --> Pausado: pausar
    Pausado --> Rodando: continuar
    Rodando --> Descansando: zerou e descansa
    Descansando --> Rodando: acabou o descanso
    Rodando --> Esperando: zerou e pausa
    Esperando --> Rodando: começar
    Descansando --> Esperando: a página recarregou
    Rodando --> Fim: último bloco
```

O Roteiro é uma sequência de até 30 blocos, cada um com skill, duração e o que fazer ao zerar.
São cinco fases e nenhuma combinação de "ligado/desligado" espalhada pela tela: toda mudança
passa por funções puras que recebem um estado e devolvem outro. Quem está em "segue" nem sai de
*Rodando*: zera um bloco e já está no próximo.

- **Cada bloco é salvo sozinho, com a própria chave.** Se a rede cair no terceiro, os dois
  primeiros já estão no saldo e o terceiro é reenviado sem duplicar.
- **Pular credita só o que foi feito.** Encerrar no meio também, e pede confirmação.
- **Descanso não vira prática.** Se a página recarrega durante ele, o Roteiro espera a pessoa
  voltar em vez de contar o tempo fora.

---

## 7. Conquistas e progresso: a conta é do banco

São 19 conquistas, e algumas pedem perguntas difíceis: três dias por semana, quatro semanas
seguidas, na mesma skill; voltar depois de uma semana parado; um ano inteiro sem pular um mês.
Todas saem de **uma única consulta**, com funções de janela. "Sete dias seguidos", por exemplo,
não precisa de laço nem de contador:

```sql
-- Se a 6ª linha para trás é exatamente 6 dias antes, não faltou nenhum.
select dia
from (select dia, lag(dia, 6) over (order by dia) as anterior
      from dias_praticados) d
where dia - anterior = 6;
```

<sub>Trecho simplificado para ilustrar a ideia.</sub>

- **Retroativas.** Como tudo é calculado a partir das sessões, uma conquista criada hoje vale
  para o que foi praticado meses atrás, com a data certa.
- **Avisadas uma vez só.** Marcar como avisada e devolver o aviso são a mesma operação. Com o
  app aberto em dois aparelhos, só um comemora.
- **Progresso em duas respostas pequenas.** A sequência e o mapa do ano são calculados no
  banco, no fuso horário de quem usa. Antes, o app baixava o histórico inteiro para fazer essa
  conta na tela.

---

## 8. Importar uma planilha

| O arquivo traz | O que o Horu faz |
|---|---|
| `;`, `,` ou tabulação | descobre o separador pela primeira linha |
| acentos do Excel (Windows-1252) | reconhece e converte |
| `90`, `1:30`, `1h30`, `45 min` | entende tudo como minutos |
| `0,5` | recusa: meia hora ou meio minuto? |
| `31/11/2026` | recusa: essa data não existe |
| uma skill que não está na conta | recusa a linha e diz qual |
| uma linha que já entrou antes | reconhece e não duplica |

Uma linha ruim não derruba as outras: a prévia mostra o que entra e o motivo de cada recusa,
antes de gravar. O banco confere tudo outra vez e responde linha por linha. Arquivos grandes
vão em lotes; se a conexão cair no meio, o que entrou fica, e basta importar de novo.

---

## 9. Segurança

- **Cada um vê o que é seu.** As políticas de RLS filtram no próprio Postgres: uma consulta
  errada na tela não mostra dados de outra pessoa.
- **Permissão dada uma a uma.** As operações são funções com acesso concedido explicitamente.
  Sem login, a única liberada é a que informa quantas vagas restam no beta.
- **Administrador não é um campo do perfil.** Fica à parte, fora do alcance do navegador, então
  ninguém se promove editando a própria conta.
- **O limite do beta é do servidor.** As vagas são conferidas quando a conta nasce, inclusive
  pelo Google. O número que aparece na tela é só informativo.
- **A foto é reduzida antes de subir.** O navegador recorta para 256 px, e cada pessoa só
  escreve na própria pasta.

---

## 10. Rede e desempenho

Cada chamada ao banco consome tráfego, então o app fala pouco. Estes são os ritmos:

| O quê | Quando | Por quê |
|---|---|---|
| rascunho da sessão | a cada 15 s, só no aparelho | perde no máximo 15 s se o navegador travar, sem gastar rede |
| sinal de sessão viva | a cada 60 s | sobra folga antes de a sessão ser dada como parada |
| presença | a cada 5 min | abrir o app e voltar logo depois é uma visita só |
| tela escondida | nunca | o que não está à vista não busca dados |

O pacote inicial caiu de **805 para 484 kB** quando Progresso, Perfil e Roteiro passaram a ser
carregados sob demanda. Se um desses pedaços não chegar (sem rede, ou uma aba antiga depois de
uma versão nova), só aquela parte mostra "Recarregar": uma prática em andamento continua.

---

## 11. Dois idiomas

A chave de cada tradução é a própria frase em português. O código se lê em português, e uma
tradução que falte aparece em português, nunca como um código quebrado na tela. Um teste lê o
código-fonte, junta todas as frases e falha se alguma não tiver inglês. Até as mensagens que
vêm do banco passam pela tradução.

---

## 12. Design: o anel

<p align="center">
  <img src="imagens/temas.png" width="640" alt="A tela Hoje dividida na diagonal: metade no tema claro, metade no escuro">
</p>

O anel é o logotipo, a meta do dia, o relógio e o nível de cada skill. Ele fecha devagar e não
quebra quando a pessoa falta, e o texto acompanha: *"Parar um dia não é falhar. O anel espera."*

| Elemento | Escolha |
|---|---|
| Cor | índigo `#2a3aa8` sobre cinza quase branco; à noite, lavanda `#8e9bff` sobre azul profundo |
| Letra | Zen Maru Gothic na interface, DM Mono nos números, para o relógio não dançar |
| Volume | cartões arredondados com uma borda inferior mais escura, como botões que dá vontade de apertar |
| Som | sinos e melodias sintetizados na hora pelo navegador, sem arquivo de áudio |

---

## 13. Como a qualidade é verificada

| Nível | Testes | O que cobre |
|---|:---:|---|
| Lógica pura | 132 | relógio, Roteiro, recuperação, CSV, datas, idiomas, avisos |
| Banco | 115 | as migrations num Postgres de verdade (PGlite, em WebAssembly), com tentativas de burlar cada regra |
| Navegador real | 58 | o app inteiro num navegador controlado por código, com o servidor simulado: queda de rede, página recarregada no meio, outro aparelho, idioma, cadastro sem vaga |

Os problemas que mais ensinaram não apareciam em teste de função:

| Sintoma | Causa | O que mudou |
|---|---|---|
| função nova no banco nascia liberada para visitantes | é o padrão do Supabase hospedado, e o Postgres de teste era mais fechado que o real | o banco de teste imita a produção, e um teste confere função por função |
| acentos estragados na importação | o Excel salva CSV em Windows-1252, e os testes usavam texto pronto em vez dos bytes do arquivo | o arquivo é lido em bytes, e o teste também |
| voltar para a aba recarregava tudo | a biblioteca de login avisa de novo "sessão iniciada" cada vez que a aba ganha foco | só uma troca real de conta recarrega |
| lembrete impossível no iPhone | o iOS só entrega notificação com o app na Tela de Início | a tela de Ajustes detecta e orienta a instalar |

---

## 14. Renúncias conscientes

| Escolha | Ganho | Preço |
|---|---|---|
| Sem servidor próprio: regras em SQL | nada para manter no ar, e a regra mora ao lado do dado | SQL é mais difícil de testar; por isso a suíte roda num Postgres de verdade |
| Saldo na nuvem, não no aparelho | o mesmo banco de horas no celular e no computador | sem internet o relógio conta, mas o registro espera a rede voltar |
| Tempo com a aba fechada não entra direto | o saldo continua confiável | quem esqueceu de abrir o app precisa lançar à mão |
| Português como chave da tradução | o código se lê na língua em que penso | mudar uma frase exige atualizar a tradução (o teste cobra) |
| Roteiro só para administradores | um recurso grande testado em uso real antes de abrir | quem está no beta ainda não vê |
| Migrations aplicadas à mão | cada passo conferido antes de tocar em dados reais | exige disciplina com a ordem |

---

<sub>© 2026 Ares. Texto e imagens desta página: todos os direitos reservados.
O código-fonte do Horu não é público.</sub>
