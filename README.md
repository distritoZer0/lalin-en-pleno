<p align="center">
  <img src="imaxes/logo_lalin_en_pleno.svg" alt="Logotipo de Lalín en Pleno" width="160">
</p>

# Lalín en Pleno

**[Abrir o buscador de plenos](https://distritozer0.github.io/lalin-en-pleno/)**

Cada pleno de Lalín queda gravado en YouTube.
Son case tres horas de vídeo, sen índice, sen votacións e sen nomes.
No portal de transparencia do Concello, a última acta de pleno en PDF que atopamos é de agosto de 2018 (consulta do 6 de novembro de 2026).

Por iso facemos **Lalín en Pleno**: do vídeo, a un texto que calquera pode ler.

> **Documento non oficial.** Estes textos fanse con intelixencia artificial a partir da gravación pública.
> Unha persoa revisa parte do contido, non todo.
> Non son as actas do Concello de Lalín. Non teñen validez legal.
> Cada punto leva unha ligazón ao seu minuto no vídeo: comproba alí calquera dato.

## Consultar

- **[Buscador](https://distritozer0.github.io/lalin-en-pleno/):** busca por palabra, tema, grupo ou ano.
- **[Lista de plenos](plenos/README.md):** todos os documentos, por ano.
- **[Como comprobamos estas actas](https://distritozer0.github.io/lalin-en-pleno/plenos/claro/fiabilidade_lalin_en_pleno.html):** cantos datos comprobou unha persoa e cantos estaban ben.

Para ler un pleno, entra polo buscador ou pola lista. Se abres o ficheiro aquí, en GitHub, verás o código da páxina.

## Participar

**Avisar dun erro.** Abre o pleno e preme o botón «Avisar dun erro».
Está en cada punto, nos rogos e preguntas e na lista de asistentes.
Non fai falta conta nin dar o teu nome.
O aviso non se publica. Chégalle á persoa responsable de Lalín en Pleno.
Envíase a través de Formspree, que o garda nos Estados Unidos.

**Outras vías, en GitHub.** Aquí si fai falta unha conta, e o que escribas é público.

- [Facer unha suxestión](https://github.com/distritoZer0/lalin-en-pleno/issues/new?template=2_suxestion.yml).
- [Avisar dun erro en público](https://github.com/distritoZer0/lalin-en-pleno/issues/new?template=1_avisar_dun_erro.yml).

En calquera das vías, non poñas datos persoais.

## Que hai en cada cartafol

| Cartafol | Contido |
|---|---|
| [`plenos/`](plenos/README.md) | Un documento por pleno, en versión clara e escura, e o buscador. |
| [`como_se_fai/`](como_se_fai/documentacion_tecnica.md) | Como se fai, que temas usamos, canto custa e canto tarda. |

Só se publican os plenos asinados por unha persoa responsable.
A firma vale para unha versión concreta do documento.
Se o documento cambia, non se publica ata asinalo de novo.

## Que recolle cada documento

- Quen asistiu. As saídas e chegadas que se din en voz alta.
- Cada punto da orde do día, co seu minuto no vídeo.
- Cada intervención: quen fala, en que quenda e en que minuto. Un resumo curto.
- Como votou cada grupo, e o resultado.
- Os rogos e as preguntas, e as respostas que se deron no pleno.
- O tema de cada punto e se é unha petición a outra administración ou un posicionamento. É unha clasificación automática.
- As cifras tal como se din. Non se corrixen con datos oficiais.

## Plenos que faltan ou están incompletos

Recollemos os plenos desde a constitución da corporación, o 17 de xuño de 2023, ata o 27 de novembro de 2026.

| Pleno | Que pasa |
|---|---|
| 22-01-2024, extraordinario | O [vídeo](https://www.youtube.com/watch?v=2d-mRR0JRso) non ten son. Non hai documento. |
| 30-05-2025, ordinario | O [vídeo do comezo](https://www.youtube.com/watch?v=sTBNyxrIQf4) non ten son audible. O documento empeza no punto 9. |
| 15-10-2026 e 28-10-2026 | Na canle só hai vídeos de 18 e 55 segundos. Non hai documento. |

## Como se fai

| | |
|---|---|
| ![Onda de son dividida en tres cores, unha por cada voz que fala](como_se_fai/fotogramas/1_voces.jpg) | ![Ficha dunha intervención: quen fala, en que quenda, en que minuto e un resumo nunha frase](como_se_fai/fotogramas/2_intervencion.jpg) |
| ![Lista dos puntos da orde do día, co minuto e o resultado de cada un](como_se_fai/fotogramas/3_puntos.jpg) | ![Táboa co voto de cada grupo nun punto aprobado por unanimidade](como_se_fai/fotogramas/4_votos.jpg) |

*Imaxes feitas co pleno do 28 de setembro de 2026.*

1. Collemos o son do vídeo que publica o Concello.
2. Un programa corta o son cada vez que cambia quen fala.
3. Cada corte compárase coas voces da corporación. Unha persoa revisa parte das voces dubidosas.
4. Outro programa pasa a escrito o que se di.
5. Tres programas de intelixencia artificial len esa transcrición por separado.
6. Regras automáticas comproban parte do resultado: nomes, numeración dos puntos, coherencia das votacións.
7. Se os tres programas non coinciden, decide case sempre unha persoa.
   En parte dos casos vía a proposta dos programas mentres decidía.
8. Cando os tres coinciden, o dato acéptase. Unha persoa comproba só unha parte.
9. Outros dous programas buscan na transcrición as cifras de cada documento, por separado.
   Tamén leron parte das votacións dubidosas. Se coinciden, o dato acéptase.
   Unha persoa comproba polo menos un de cada dez.
10. As respostas, os compromisos e as acusacións que detecta o programa pasan á revisión.
    O detector pode non ver algún caso.

O detalle está en [`documentacion_tecnica.md`](como_se_fai/documentacion_tecnica.md).
Os temas están en [`tematicas.md`](como_se_fai/tematicas.md).
O que custa e o que tarda está en [`tempo_custo.md`](como_se_fai/tempo_custo.md).

## Que modelos usamos

| Para que | Modelo | Onde |
|---|---|---|
| Separar e recoñecer as voces | PyAnnote | No noso ordenador |
| Pasar o son a texto | Whisper en galego, do Proxecto Nós (`whisper-large-v3-turbo-gl-v1.0`) | No noso ordenador |
| Ler a transcrición e redactar | **DeepSeek V4 Pro**, **DeepSeek V4.1 Flash** e **Gemini 2.5 Flash** (Gemini 3.8 Flash no pleno do 27-11-2026) | Por internet |
| Comprobar cifras e votacións dubidosas | **Claude Opus 5.5** e **Codex (GPT-6)** | Por internet |
| Axudar a programar e a revisar o proxecto | **Claude** e **Codex** | Por internet |

Os dous primeiros non son modelos de linguaxe (LLM): traballan co son. Os demais si.

## Canto tempo e canto diñeiro

Para os 53 plenos do mandato, unhas 128 horas de gravación:

| | Total |
|---|---|
| **Tempo de ordenador** | unhas 36 horas |
| **Gasto en modelos por internet** | uns 19 € |

Os 19 € son a redacción con DeepSeek e Gemini, coas repeticións.
Non inclúen as subscricións de Claude e Codex, as probas, a electricidade nin o traballo das persoas.
O tempo é algo maior, porque falta o dato dalgúns plenos. O custo pleno a pleno está en [`tempo_custo.md`](como_se_fai/tempo_custo.md).

## Fiabilidade

A páxina «Como comprobamos estas actas» di cantos datos comprobou unha persoa e cantos estaban ben.

Aínda non medimos o erro de todas as actas en conxunto.

Pode haber erros.
Os programas len a mesma transcrición: se esta ten un erro, poden coincidir no erro.
Pode faltar algo que ninguén dixo en voz alta, ou que ningún programa recolleu.

## Quen o fai

Proxecto cidadán de distritoZero.
