# sapiovox-render

Montaggio dei video di @sapiovox.it con i minuti gratuiti di GitHub Actions.

Il bot (privato) manda un lavoro cifrato sul ramo `job-<id>` e avvia `Montaggio`; qui il video viene montato e
rimandato cifrato sul ramo `done-<id>`, poi il bot viene avvisato e cancella i due rami. In questo repository ci sono
solo il flusso di lavoro e file cifrati: testi, voce, grafica e codice delle scene non sono leggibili.
