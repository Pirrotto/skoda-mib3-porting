[English](README.md) | **Italiano**

![Škoda Octavia IV](images/banner-it.svg)

# Porting Škoda della mod HMI MOI3 di n3oka

Adattamento per **Škoda Octavia IV** della mod HMI che **n3oka** ha sviluppato per i sistemi di infotainment MIB3 LG (MOI3) della VW Golf 8.

> **Porting concluso.** Dalla release 1133 il supporto Škoda è integrato direttamente nella mod di n3oka, in forma sperimentale e per il software 1989.
> Download, istruzioni e aggiornamenti si trovano solo nel suo repository:
> **[n3oka/MOI3-LG-VW-HMI-enhancements](https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements)**

<p align="center"><a href="https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements"><img src="images/button-it.svg" width="520" alt="Scarica la mod dal repository di n3oka"></a></p>

Questa pagina documenta il lavoro svolto. Non contiene file da scaricare.

## Risultato

| Pagina Sport e barra Škoda | Android Auto nel quadro digitale |
|---|---|
| ![Pagina Sport con strumenti e barra inferiore con tensione](images/sport-page.jpg) | ![Mappa di Android Auto nel quadro digitale](images/android-auto-cluster.jpg) |
| Porting su base 1127, 22/12/2026 | Porting su base 1127, 24/12/2026 |

Foto scattate sulla mia auto. Vie, dati del percorso e chilometraggio sono oscurati.

## Piattaforma

| | |
|---|---|
| Veicolo | Škoda Octavia IV Combi, 12/2021, quadro digitale |
| Unità | MIB3 OI (LG), schermo da 10" |
| Software | 1989 |
| Mod di partenza | MOI3 HMI enhancements di n3oka per VW Golf 8 |

## Perché serviva un porting

Golf 8 e Octavia IV condividono la piattaforma, ma non l'interfaccia. Il pacchetto per Golf non si può installare così com'è su una Škoda:

![Barra a lato sulla Golf 8, in basso sulla Octavia IV](images/layout-it.svg)

- **Disposizione dello schermo**: sulla Golf la barra è a lato, sulla Škoda è in basso. Cambiano l'area utile e le proporzioni di tutti i riquadri.
- **Risorse grafiche**: immagini, animazioni e curve di movimento hanno numerazioni diverse. Un riferimento non convertito mostra l'elemento sbagliato o blocca la pagina.
- **Skin e caratteri**: struttura delle skin e font sono propri di ogni marchio.
- **Dati del veicolo**: alcuni valori arrivano da sorgenti diverse.
- **Controlli di sicurezza**: l'installatore riconosce i file di fabbrica dalla loro impronta, che va verificata per il software Škoda.

## Cosa è stato adattato

- **Riquadri**: 422 classi grafiche ricalcolate per i quattro formati dello schermo Škoda.
- **Impostazioni avanzate**: oltre 700 classi rigenerate per ciascuna delle tre skin, con immagini, animazioni e caratteri Škoda.
- **Barra inferiore**: integrazione di livello dell'olio e tensione di bordo nella barra Škoda, al posto della minibar VW.
- **Sfondi e menu**: motivi della mod portati su Home, menu e sfondo di sistema della Škoda.
- **CarPlay e Android Auto nel quadro**: verifica delle componenti di sistema Škoda e adattamento dei controlli di compatibilità.
- **Installatore**: blocco su marca e versione software. Su un'unità non riconosciuta si ferma senza modificare nulla.

## Metodo e verifiche

Ogni release è stata portata mantenendo le funzioni dell'originale e cambiando solo ciò che sulla Škoda è diverso. Prima dell'installazione in auto, i pacchetti sono stati provati su un'unità simulata:

1. installazione da zero;
2. aggiornamento da una versione precedente;
3. reinstallazione;
4. ripristino, con confronto rispetto ai file di fabbrica;
5. controllo delle classi Java e ricerca di riferimenti Golf rimasti.

I difetti emersi in auto sono stati ricostruiti dai registri dell'unità. Fra quelli corretti: lettura errata della tensione, una pagina delle impostazioni che non si apriva e la sovrapposizione degli elementi nella barra durante le chiamate.

## Cronologia

![Linea del tempo delle release](images/timeline-it.svg)

| Base | Stato |
|---|---|
| 1115 | Primo porting: impostazioni, riquadri, barra |
| 1123 | Prima versione installata e funzionante in auto (19/12/2026) |
| 1127 | Installata in auto (22/12/2026): sfondi, stili del menu, barra |
| 1129 | Portata e provata solo su unità simulata, mai installata in auto |
| **1133** | **Supporto Škoda integrato da n3oka (24/12/2026)**; installata sulla mia auto |

## Crediti

La mod originale e l'integrazione Škoda nella release ufficiale sono opera di **n3oka**, che cita questo contributo nel README del suo progetto. Il porting descritto qui è di [Pirrotto](https://github.com/Pirrotto).

## Avvertenze

- Progetto indipendente, non affiliato a Škoda Auto, Volkswagen AG o LG. I marchi appartengono ai rispettivi proprietari.
- Modificare il software dell'infotainment è a proprio rischio e può rendere l'unità inutilizzabile.
- Per assistenza e segnalazioni fare riferimento al repository di n3oka.
