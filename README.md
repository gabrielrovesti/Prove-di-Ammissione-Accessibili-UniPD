# Prove di ammissione accessibili

Materiali per scrivere quesiti di ammissione all'università leggibili anche da chi usa uno screen reader, ha una disabilità visiva o un disturbo specifico dell'apprendimento (DSA).

La raccolta nasce dalla formazione rivolta alle commissioni delle prove di accesso dell'Università di Padova, tenuta a giugno e luglio 2025. Contiene le slide degli incontri, le linee guida di Ateneo, esempi di quesiti e modelli di documento.

Questa non è una pubblicazione ufficiale dell'Ateneo. Specifiche e modelli si riferiscono all'anno accademico 2025/2026: per scadenze e procedure in vigore fanno fede le comunicazioni dell'Università.

## Da dove iniziare

- **Per scrivere una prova:** leggi le [linee guida](linee-guida/linee-guida-prove-ammissione.pdf), poi cerca tra gli [esempi](#esempi) il tipo di quesito che ti serve.
- **Per una panoramica completa:** sfoglia la [presentazione del 2025](formazione/presentazione-2025.pdf).
- **Per scrivere formule in LaTeX:** vai agli [esempi LaTeX](#esempi-latex).
- **Per controllare un documento:** segui la [verifica rapida](#verifica-rapida).

## Indicazioni principali

- Usa un carattere senza grazie (Arial, Verdana), interlinea di almeno 1,5 e testo allineato a sinistra.
- Usa almeno 18 punti nella versione ad alta leggibilità. I modelli della prova standard prevedono invece 12 punti per il testo e 10 per le risposte.
- Usa gli stili di intestazione e gli elenchi del programma, non la formattazione manuale.
- Non affidare un'informazione al solo colore.
- Evita le tabelle quando basta un elenco. Se servono, tienile semplici e aggiungi una descrizione.
- Descrivi in modo breve e univoco le immagini necessarie a rispondere, senza suggerire la risposta. Segna le altre come decorative.
- Accompagna formule e reazioni chimiche con una descrizione a parole.
- Indica gli spazi da completare con (...), non con lunghe sequenze di trattini o punti.
- Scrivi per esteso sigle e acronimi almeno la prima volta.

Altri casi pratici sono nelle [domande frequenti](domande-frequenti.md).

## Esempi

| File | Contenuto |
| --- | --- |
| [01](esempi/01-testo-non-corretto.pdf) | Testo con formattazione poco leggibile, da evitare |
| [02](esempi/02-testo-corretto.pdf) | Lo stesso testo con formattazione leggibile |
| [03](esempi/03-paragrafi-corretto.pdf) | Lo stesso testo diviso in paragrafi |
| [04](esempi/04-intestazioni-corretto.pdf) | Testo organizzato con intestazioni |
| [05](esempi/05-colore-non-corretto.pdf) | Quesito che dipende dal solo colore, da evitare |
| [06](esempi/06-colore-corretto.pdf) | Lo stesso quesito con i termini indicati anche nel testo |
| [07](esempi/07-conto-economico.pdf) | Conto economico presentato come elenco |
| [08](esempi/08-brano-con-tabella.pdf) | Brano da completare con rimando a una tabella, da evitare |
| [09](esempi/09-sequenza-da-decifrare.pdf) | Sequenza alfanumerica da decifrare, difficile con uno screen reader |
| [10](esempi/10-figura-numero-mancante.pdf) | Figura con una successione di numeri e descrizione |
| [11](esempi/11-grafico-retta.pdf) | Grafico di una retta con descrizione |
| [12](esempi/12-grafico-parabola.pdf) | Grafico di una parabola con descrizione |
| [13](esempi/13-molecola.pdf) | Struttura di una molecola con descrizione |
| [14](esempi/14-bifore-trifore.pdf) | Fotografia di architettura senza descrizione nel testo |
| [15](esempi/15-numeri-e-lettere.pdf) | Numeri con segno, lettere e simboli di confronto |
| [16](esempi/16-formula-immagine.pdf) | Formula inserita come immagine, con descrizione |
| [17](esempi/17-reazione-chimica.pdf) | Reazione chimica con descrizione |
| [18](esempi/18-codice-indentazione.pdf) | Codice la cui struttura dipende dall'indentazione |
| [19](esempi/19-formula-latex.pdf) | Espressione matematica con il relativo codice LaTeX |

La [raccolta di confronti](esempi/raccolta-confronti.pdf) affianca versioni inaccessibili e accessibili di quesiti di varie discipline.

### Esempi LaTeX

Ogni esempio comprende il sorgente e il PDF.

| Esempio | Contenuto |
| --- | --- |
| Formula singola: [sorgente](esempi/latex/formula-accsupp.tex), [PDF](esempi/latex/formula-accsupp.pdf) | Testo alternativo scritto a mano con [accsupp](https://ctan.org/pkg/accsupp) |
| Più formule: [sorgente](esempi/latex/formule-axessibility.tex), [PDF](esempi/latex/formule-axessibility.pdf) | Testo alternativo generato da [axessibility](https://ctan.org/pkg/axessibility) o scritto a mano |
| Prova completa: [sorgente](esempi/latex/prova-completa.tex), [PDF](esempi/latex/prova-completa.pdf) | Cinque quesiti in 18 punti, con formule lette in italiano |
| Quiz con tag: [sorgente](esempi/latex/quiz-pdf-ua.tex), [PDF](esempi/latex/quiz-pdf-ua.pdf) | Gli stessi quesiti con i tag generati da LaTeX. Richiede una distribuzione recente |

La lettura delle formule cambia secondo il lettore PDF e lo screen reader: prova sempre il file finale.

## Modelli

- Griglie per le domande con [3](modelli/3alternative.docx), [4](modelli/4alternative.docx) o [5](modelli/5alternative.docx) alternative di risposta
- [Foglio di istruzioni per i candidati](modelli/istruzioni.docx)
- [Esempio di griglia compilata](modelli/domande_esempio.docx)
- Specifiche di consegna 2025/2026, in [Word](modelli/specifiche-prove-accesso-2025.docx) e [PDF](modelli/specifiche-prove-accesso-2025.pdf)

## Formazione

- Presentazione 2025 di Gabriel Rovesti, in [PDF](formazione/presentazione-2025.pdf) e [PowerPoint](formazione/presentazione-2025.pptx)
- [Link alla registrazione dell'incontro del 26 giugno 2025](formazione/registrazione-2025-06-26.docx)
- Edizioni precedenti: Cristian Bernareggi ([PDF](formazione/archivio/presentazione-bernareggi.pdf)) e Alessandro Albano ([PDF](formazione/archivio/presentazione-albano.pdf), [PowerPoint](formazione/archivio/presentazione-albano.pptx))

## Strumenti

- [Guida a software ed estensioni](strumenti/software-accessibilita.pdf): screen reader, controllo del contrasto, simulatori e strumenti per la matematica
- [Modello di presentazione accessibile](strumenti/presentazione-accessibile.pptx) per PowerPoint

### Verifica rapida

1. Ascolta il documento con uno screen reader, per esempio [NVDA](https://www.nvaccess.org/download/), che è gratuito. Ogni quesito deve essere comprensibile senza guardare lo schermo.
2. Controlla che intestazioni, elenchi e tabelle siano riconosciuti come tali.
3. Misura il contrasto con il [Contrast Checker di WebAIM](https://webaim.org/resources/contrastchecker/): per il testo normale serve almeno 4,5:1.
4. Guarda il documento in scala di grigi e verifica che non si perdano informazioni.
5. Ingrandisci al 200% e controlla che resti leggibile.

I controlli automatici di Word e Acrobat aiutano, ma non sostituiscono l'ascolto.

## Crediti

La presentazione del 2025 è di Gabriel Rovesti e adatta il lavoro di Cristian Bernareggi e Alessandro Albano. Linee guida, specifiche e modelli per le prove sono dell'Università di Padova.

I testi su Leopardi (esempi 01-04) provengono da Wikipedia, con licenza [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/deed.it).

## Contatti

Per errori o proposte, apri una [segnalazione su GitHub](https://github.com/gabrielrovesti/Prove-di-Ammissione-Accessibili-UniPD/issues). Per informazioni sui servizi dell'Ateneo, consulta la pagina [Formazione e consulenza per costruire contesti inclusivi](https://www.unipd.it/formazione-consulenza-contesti-inclusivi).
