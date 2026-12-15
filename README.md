# Desempenho de um CRM em produção

A reclamação era "clico em Conversas e demora 2 segundos". Aqui está o que medi, o que mudei e o que precisei desfazer.

## Antes e depois

| | Antes | Depois |
|---|---:|---:|
| Colega move um card e ele muda na minha tela | 14,4 s | 1,4 s |
| Colega troca o nome de um contato e eu vejo | 8,2 s | 1,6 s |
| Idas ao servidor para abrir uma conversa | 14 a 20 | 2 |
| Voltar para a lista de conversas | 1,56 s | 0,56 s |
| Dados baixados na segunda abertura | 4,03 MB | 0,79 MB |
| Fonte de ícones | 3,1 MB | 206 KB |
| Consulta do tempo de resposta da equipe | 5 a 7 s | 0,4 s |

## Causas

**Pedidos em fila.** Cada painel buscava o próprio dado ao montar. Eram 20 idas em 3 ondas, com cerca de 90 ms de custo fixo cada. Passei a juntar as leituras do mesmo instante num lote.

**Download repetido.** As telas e cerca de 70 arquivos passavam pela conferência de sessão em toda abertura. Separei código público de dado, com lista fechada, e as telas passaram a responder 304.

**Espera desnecessária.** Favoritar, marcar como lida e mover um card agora aparecem na hora. Se o servidor recusa, a tela volta ao estado anterior.

**Animação de sombra.** Um efeito num botão fazia o navegador redesenhar a página a cada quadro, mesmo parada. Troquei por `opacity` e `transform`.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    C[Clique] --> G{Cópia recente?}
    G -->|sim| M[Mostra a cópia] --> R[Confere no servidor]
    G -->|não| L[Lote de leituras]
    R -->|mudou| T[Atualiza a tela]
    L --> T
    AV[Aviso ao vivo] -->|descarta a cópia| G
```

## O que não funcionou

- Troquei a forma de mudar de área e piorou: Oportunidades foi de 202 para 287 ms. Ficou desligado.
- Carreguei os dados da entrada pelo servidor. Economizou de 5 a 8 idas, mas a tela não abriu antes, porque o gargalo era montar a página.
- Desfiz uma otimização que parecia ter piorado 0,73 s. Depois vi que a métrica punia a versão nova por mostrar mais informação mais cedo. Corrigi a medição e a mudança voltou ([detalhes](https://github.com/iTristaoo/debugging-notes#4-a-otimização-parecia-ter-piorado)).

## Como medi

- Do clique até o dado aparecer na tela.
- Versão antiga e nova lado a lado, no mesmo banco, usando a mediana de várias rodadas.
- Em produção, coleta anônima do tempo de abrir cada área, da resposta ao clique e das travadas, com a função responsável.

Case anonimizado: sem nome de cliente e sem dado real. O código é privado.
