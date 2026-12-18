# Documentación técnica de Lalín en Pleno

Este documento explica como se fai cada texto, que se comproba e que límites ten.
Non é unha guía de instalación: o código non está neste repositorio.

## Fonte

A única fonte do que se di é a gravación pública de cada pleno, na canle de YouTube do Concello de Lalín.
Os nomes das persoas electas tómanse das candidaturas publicadas no Boletín Oficial da Provincia.

## Pasos

| Paso | Que se fai | Con que |
|---|---|---|
| 1. Son | Descárgase o son do vídeo. | Programa propio |
| 2. Quendas de voz | Córtase o son cada vez que cambia quen fala. | PyAnnote, no noso ordenador |
| 3. Quen fala | Compárase cada voz coas voces da corporación. Unha persoa revisa parte das dubidosas. | PyAnnote, no noso ordenador |
| 4. Transcrición | Pásase a escrito cada corte. | `whisper-large-v3-turbo-gl-v1.0`, do Proxecto Nós, no noso ordenador |
| 5. Limpeza | Corríxense nomes de persoas e lugares cunha lista validada. | Regras fixas |
| 6. Redacción | Tres modelos len a transcrición por separado. Cada un propón puntos, votos, resumos e rogos. | DeepSeek V4 Pro, DeepSeek V4.1 Flash e Gemini Flash, por internet |
| 7. Comparación | Regras fixas comparan as tres propostas e separan os casos dubidosos. | Programa propio |
| 8. Revisión | Unha persoa decide os casos dubidosos escoitando o corte de son. | Persoa |
| 9. Segunda lectura | Dous modelos comproban por separado cifras e parte das votacións dubidosas. | Claude Opus 5.5 e Codex (GPT-6), por internet |
| 10. Control | Unha lista de comprobacións debe dar ben en todos os puntos. | Programa propio |
| 11. Firma | Unha persoa asina unha versión concreta de cada documento. | Persoa |

## Regras de contido

- O documento recolle o que se di. Non se corrixe unha cifra co dato oficial, aínda que sexa distinta.
- As votacións din o resultado e o sentido do voto de cada grupo. Non levan reconto de votos.
- Se algo non se oe ou non se sabe, dise que non consta. Non se adiviña.
- As entradas e saídas recóllense só se alguén as di en voz alta.
- Os fallos do aparello de votación non se recollen.

## Cando se acepta un dato

1. **Coinciden os tres modelos do paso 6.** Acéptase. Unha persoa comproba só unha parte.
2. **Non coinciden.** Decide case sempre unha persoa.
3. **Coinciden os dous modelos do paso 9.** Acéptase só se unha persoa comproba polo menos un de cada dez datos dese tipo
   e falla como máximo un de cada dez. Se falla máis, revísanse todos.

Cada documento di ao pé cantos datos decidiron dous modelos sen revisión dunha persoa.

## Comprobacións antes de publicar

- O documento ten todas as partes e os puntos están ben numerados.
- Cada cifra do texto ten unha decisión gardada.
- O voto que di o texto é o mesmo que o da ficha da votación.
- Non queda ningún caso dubidoso sen decidir.
- As páxinas levan o aviso de intelixencia artificial e a ligazón ao minuto.
- O documento non cambiou desde que se asinou.

## Límites

- Todos os modelos parten da mesma transcrición. Un erro nela pode pasar sen que ninguén o vexa.
- Se ningún modelo recolle algo, pode faltar.
- Ninguén revisou enteiros os resumos das intervencións.
- O tema e a función de cada punto son unha clasificación automática. As listas están en [`tematicas.md`](tematicas.md).
- O erro de todas as actas en conxunto aínda non está medido.

Os recontos das comprobacións feitas están na páxina «Como comprobamos estas actas».

## Tempo e custo

O custo da redacción e os tempos medidos están en [`tempo_custo.md`](tempo_custo.md).

## Datos persoais

O son e as voces trátanse no noso ordenador. Aos modelos por internet só se lles envía texto da transcrición.
